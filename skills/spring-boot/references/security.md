# Security - Spring Security 7

## OAuth2 Resource Server (JWT)

The default for a REST API: an authorization server (Keycloak, Spring Authorization Server, a cloud identity provider) signs users in and issues the tokens; the API only validates them. Needs `spring-boot-starter-security-oauth2-resource-server`.

```yaml
# application.yml - Spring Boot creates the JwtDecoder from it and checks signature, expiry and issuer
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: ${OIDC_ISSUER:http://localhost:8080/realms/demo}
```

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())  // safe only because the token travels in a header, never in a cookie
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health/**").permitAll()
                .requestMatchers("/api/v1/users/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthenticationConverter())))
            .build();
    }

    /** Maps the top-level {@code roles} claim to {@code ROLE_<role>} authorities. */
    private static JwtAuthenticationConverter jwtAuthenticationConverter() {
        var authorities = new JwtGrantedAuthoritiesConverter();
        authorities.setAuthoritiesClaimName("roles");
        authorities.setAuthorityPrefix("ROLE_");

        var converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(authorities);
        return converter;
    }
}
```

- **Do not write your own login, token issuing or JWT filter.** Hand-written versions tend to accept a refresh token as an access token, and have no revocation or key rotation. Login, refresh and logout belong to the authorization server.
- The project has no authorization server: add Keycloak to Docker Compose, or ask the user which one they use.
- Keycloak puts realm roles in `realm_access.roles`, not in `roles`: use the converter from `ui-contract.md` §7.
- Set `spring.security.oauth2.resourceserver.jwt.audiences` when the same issuer serves several APIs.
- A browser client on another origin needs a `CorsConfigurationSource` bean with explicit origins and `.cors(Customizer.withDefaults())`. An API built for a UI is same-origin and needs no CORS (`ui-contract.md`).
- A server-rendered application with session cookies is a different case: keep CSRF protection on and use `oauth2Login()`.

## Method Security

The principal is a `Jwt`: `authentication.name` is its `sub` claim, other claims are in `authentication.principal.claims`.

```java
@Service
@Transactional(readOnly = true)
public class ProfileService {
    private final ProfileRepository profileRepository;

    public ProfileService(ProfileRepository profileRepository) {
        this.profileRepository = profileRepository;
    }

    @PreAuthorize("hasRole('ADMIN') or #subject == authentication.name")
    public ProfileResponse findBySubject(String subject) {
        return profileRepository.findBySubject(subject)
            .map(ProfileResponse::from)
            .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Profile not found"));
    }

    @Transactional
    @PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
    public void delete(Long id) {
        profileRepository.deleteById(id);
    }
}
```

Check before the write with `@PreAuthorize`; `@PostAuthorize` runs after the method body. Method security, like `@Transactional`, does not apply to a call through `this`.

## SSL Bundles & Certificate Hot Reload

Spring Boot 3.1+ provides unified SSL configuration via SSL Bundles, with automatic reload when certificates change on disk.

### PEM-based SSL Bundle (e.g., cert-manager on Kubernetes)

```yaml
# application.yml
spring:
  ssl:
    bundle:
      pem:
        server:
          reload-on-update: true
          keystore:
            certificate: /etc/ssl/certs/tls.crt
            private-key: /etc/ssl/certs/tls.key
          truststore:
            certificate: /etc/ssl/certs/ca.crt

server:
  port: 8443
  ssl:
    bundle: server
```

### Applying SSL Bundles to RestClient

```java
@Configuration
public class RestClientSslConfig {

    @Bean
    public RestClient secureRestClient(RestClient.Builder builder, SslBundles sslBundles) {
        return builder
            .baseUrl("https://internal-service")
            .apply(b -> b.requestFactory(
                ClientHttpRequestFactories.get(
                    ClientHttpRequestFactorySettings.DEFAULTS
                        .withSslBundle(sslBundles.getBundle("server"))
                )))
            .build();
    }
}
```

### JKS-based SSL Bundle

```yaml
spring:
  ssl:
    bundle:
      jks:
        server:
          reload-on-update: true
          keystore:
            location: classpath:keystore.p12
            # credentials: configure via environment variables
            type: PKCS12
```

When `reload-on-update: true` is set, Spring Boot watches the certificate files and automatically reloads the SSL context when they change — no application restart required. This works seamlessly with Kubernetes cert-manager, which writes renewed certificates to the mounted Secret volume.

## Quick Reference

| Annotation | Purpose |
|------------|---------|
| `@EnableWebSecurity` | Enables Spring Security |
| `@EnableMethodSecurity` | Enables method-level security annotations |
| `@PreAuthorize` | Checks authorization before method execution |
| `@PostAuthorize` | Checks authorization after method execution |
| `@Secured` | Role-based method security; only with `@EnableMethodSecurity(securedEnabled = true)`, prefer `@PreAuthorize` |
| `@WithMockUser` | Mock authenticated user in tests |
| `@AuthenticationPrincipal` | Inject current user in controller |

## Security Best Practices

- Always use HTTPS in production
- Use SSL Bundles with `reload-on-update: true` for zero-downtime certificate rotation
- Leave login, passwords, token refresh and logout to the authorization server
- Keep client secrets in environment variables or mounted secrets
- Validate all user inputs
- Log security events
- Keep dependencies updated
- Keep CSRF protection on whenever the browser authenticates with a cookie
