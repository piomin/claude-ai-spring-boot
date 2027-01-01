# Supply Chain - SBOM (CycloneDX, SPDX)

Every application ships a Software Bill of Materials: a machine-readable list of what is inside the jar, with a package URL (`purl`), version, hashes and licence for each component. Vulnerability and licence scanners (Trivy, Grype, OWASP Dependency-Track, Snyk) read it instead of guessing from the image.

| What | Where | Required |
|------|-------|----------|
| CycloneDX JSON SBOM of the application | `META-INF/sbom/application.cdx.json` inside the jar | always |
| `sbom` Actuator endpoint | `/actuator/sbom`, `/actuator/sbom/application` | always, never public: behind a token, or on an unpublished management port when the app has no Spring Security (section 2) |
| SBOM as a CI build artifact | the CI run's artifacts | always |
| SPDX JSON SBOM | `META-INF/sbom/application.spdx.json`, Maven profile `spdx` | only when the user or a compliance tool asks for SPDX |
| Vulnerability gate on the SBOM | CI step that fails the build | only when the user asks for a gate |

## 1. Generate the SBOM (Maven)

`spring-boot-starter-parent` manages and preconfigures `cyclonedx-maven-plugin`. Declaring it without a version or configuration is enough:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.cyclonedx</groupId>
            <artifactId>cyclonedx-maven-plugin</artifactId>
        </plugin>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

What the parent configures (Spring Boot 4.2): goal `makeAggregateBom` in the `generate-resources` phase, `projectType` `application`, JSON output named `application.cdx` in `${project.build.outputDirectory}/META-INF/sbom`. So `./mvnw package` puts `META-INF/sbom/application.cdx.json` into the jar, and the test classpath has it during `./mvnw verify`. The plugin version comes from the Boot BOM (2.9.x writes CycloneDX 1.6); do not pin an older one. Test-scoped dependencies are left out, so the SBOM lists what runs in production.

- **No `spring-boot-starter-parent`** (the Boot BOM is imported instead): copy that execution into the plugin declaration, with `<version>${cyclonedx-maven-plugin.version}</version>`.
- **Print it from a built jar:** `java -Djarmode=tools -jar target/<app>.jar sbom`.
- **Do not** generate the SBOM in a later phase (`package`, `verify`): it would miss the jar.

### Multi-module builds

Declare `cyclonedx-maven-plugin` in each **deployable** module next to its `spring-boot-maven-plugin` (for CQRS: `<name>-command-service`, `<name>-query-service`, and the gateway when there is one), never in the parent `pom.xml` or in a library module such as `<name>-events`. Run from the root, each service jar gets its own `META-INF/sbom/application.cdx.json`, listing the shared modules it depends on (`pkg:maven/<groupId>/<name>-events@<version>`) as components.

### SPDX (opt-in)

Add SPDX only when the user or a compliance tool needs it, as a profile so the default build stays fast:

```xml
<profiles>
    <profile>
        <id>spdx</id>
        <build>
            <plugins>
                <plugin>
                    <groupId>org.spdx</groupId>
                    <artifactId>spdx-maven-plugin</artifactId>
                    <version>${spdx-maven-plugin.version}</version> <!-- not in the Boot BOM: set it in <properties> -->
                    <executions>
                        <execution>
                            <phase>generate-resources</phase> <!-- the default, verify, is after package -->
                            <goals>
                                <goal>createSPDX</goal>
                            </goals>
                            <configuration>
                                <spdxFile>${project.build.outputDirectory}/META-INF/sbom/application.spdx.json</spdxFile>
                                <sbomType>build</sbomType> <!-- dependencies only, no source files -->
                            </configuration>
                        </execution>
                    </executions>
                </plugin>
            </plugins>
        </build>
    </profile>
</profiles>
```

`./mvnw -Pspdx package` then carries an SPDX 2.3 JSON document next to the CycloneDX one. The parameter is `spdxFile`, not `spdxFileName`.

## 2. Actuator Endpoint

Spring Boot detects `classpath:META-INF/sbom/application.cdx.json` and serves it as the SBOM `application`. Like every endpoint but `health`, it is not exposed over HTTP until listed:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,sbom   # plus metrics, prometheus, ... as the app needs
  endpoint:
    sbom:
      additional:
        spdx:   # only with the spdx profile; optional: keeps startup working without it
          location: "optional:classpath:META-INF/sbom/application.spdx.json"
```

- `GET /actuator/sbom` answers `{"ids": ["application"]}` (`"spdx"` too with the profile).
- `GET /actuator/sbom/application` answers the document as `application/vnd.cyclonedx+json`. The SPDX one is `application/spdx+json`.
- A GraalVM native image built with an SBOM adds the id `native-image` without any configuration.

**Never public.** The SBOM lists every library and version in the application: for an attacker, it is a list of the CVEs to try. Who can read it depends on whether the app uses Spring Security:

| Situation | Rule |
|-----------|------|
| Spring Security (also every API built for a UI) | `sbom` falls under "every Actuator endpoint except `health/**` and `info` needs a token": keep `anyRequest().authenticated()` last, and never add `/actuator/sbom` or `/actuator/**` to a `permitAll()`. If the app has an operator or admin role, restrict `/actuator/**` to it after the public matchers: `.requestMatchers("/actuator/**").hasRole(ADMIN)` |
| No Spring Security | Expose `sbom` only on a separate management port (`management.server.port: 9090`) that no Service port, Route or Ingress publishes. Otherwise do not expose it over HTTP: the jar and the CI artifact still carry the SBOM |

An API built for a UI keeps `health` and `info` public as before (`references/ui-contract.md` §7); the UI's nginx proxies only `/actuator/{health,info}`, never `/actuator/sbom`. A scanner calls `/actuator/sbom/application` with a `client_credentials` token from `<realm>-api`.

## 3. Tests

The default build can drop the SBOM unnoticed (a plugin removed from `pom.xml`, a wrong phase). Two tests catch it:

```java
// Plain JUnit test: the SBOM is generated and describes this application
class SbomTest {

    @Test
    @DisplayName("The build writes a CycloneDX SBOM of this application to the classpath")
    void sbomIsGenerated() throws IOException {
        ClassPathResource sbom = new ClassPathResource("META-INF/sbom/application.cdx.json");
        assertThat(sbom.exists()).as("run with ./mvnw verify, not only from the IDE").isTrue();

        JsonNode bom = JsonMapper.builder().build().readTree(sbom.getInputStream());
        assertThat(bom.path("bomFormat").asString()).isEqualTo("CycloneDX");
        assertThat(bom.path("metadata").path("component").path("purl").asString())
                .startsWith("pkg:maven/pl.piomin.services/<artifactId>@");
        assertThat(bom.path("components")).isNotEmpty()
                .allSatisfy(component -> assertThat(component.path("purl").asString()).startsWith("pkg:maven/"));
    }
}
```

- **Integration test** (`testing-patterns`, `references/integration-tests.md`): `/actuator/sbom` without a token returns 401, next to `/actuator/env`. With an OAuth2 resource server, also assert, using a token from `SecurityMockMvcRequestPostProcessors.jwt()` (`spring-boot-starter-security-test`, `@AutoConfigureMockMvc`) or a Keycloak Testcontainer, that `/actuator/sbom` with a token returns 200 and `ids` contains `application`: 401 alone does not prove the endpoint is exposed.
- **No Spring Security:** assert that the main port answers 404 for `/actuator/sbom`, and the management port answers 200 (`@SpringBootTest(webEnvironment = RANDOM_PORT)` with `management.server.port=0`, `@LocalManagementPort`).

## 4. CI

Publish the SBOM of every build as an artifact, so a scanner or Dependency-Track can take it without rebuilding. Match the CI the project already has (`conventions`):

```yaml
# GitHub Actions, after ./mvnw -B verify
- uses: actions/upload-artifact@v4
  with:
    name: sbom
    path: "**/target/classes/META-INF/sbom/*.json"   # one per deployable module in a multi-module build
```

```yaml
# CircleCI, in the build-and-test job after ./mvnw verify
- store_artifacts:
    path: target/classes/META-INF/sbom
    destination: sbom
```

A **vulnerability gate**, only when the user asks for one, scans the same file; both scanners read CycloneDX JSON:

```yaml
# GitHub Actions: Grype through anchore/scan-action
- uses: anchore/scan-action@v7
  with:
    sbom: target/classes/META-INF/sbom/application.cdx.json
    severity-cutoff: critical   # fail the build from this severity
```

```bash
# any CI, or locally
trivy sbom --exit-code 1 --severity CRITICAL target/classes/META-INF/sbom/application.cdx.json
grype sbom:target/classes/META-INF/sbom/application.cdx.json --fail-on critical
```

## 5. Container Images

- **The application SBOM survives packaging.** It is a classpath resource of the jar, so `/actuator/sbom/application` works the same in a Paketo image, in a layered Dockerfile image (`java -Djarmode=tools -jar app.jar extract --layers`) and with `java -jar`.
- **Paketo Buildpacks** (`./mvnw spring-boot:build-image`) also write SBOMs of the image's layers (JVM, launch helpers, application dependencies) in CycloneDX, SPDX and Syft JSON. Read them with `pack sbom download <image> --output-dir sbom`; they are under `sbom/layers/sbom/launch/<buildpack>/`. Publish them from the image job as you publish the application SBOM.
- **Dockerfile images** carry no image SBOM. Generate one in CI from the built image, `syft <image> -o cyclonedx-json=image.cdx.json`, when the user needs the OS packages covered too.

## Checklist

- [ ] `cyclonedx-maven-plugin` declared in every deployable module, without a version, and not in the parent or library modules
- [ ] `META-INF/sbom/application.cdx.json` is in the jar (`unzip -l target/*.jar | grep sbom`)
- [ ] `sbom` exposed, and readable only with a token or on an unpublished management port
- [ ] `SbomTest` and the 401 assertion in the status-endpoint integration test
- [ ] CI publishes the SBOM as an artifact; a gate only when asked
- [ ] SPDX only as the `spdx` profile, and only when asked
