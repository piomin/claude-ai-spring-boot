# Spring Boot Conventions and Outdated Patterns

The rules are in the `conventions` skill (Mandatory Rules, Code Quality Standards); do not restate them in findings, cite the rule. This file only says what to grep for and lists outdated APIs `conventions` does not name.

## Where the rules are
| Topic | Source |
|-------|--------|
| No Lombok, constructor injection, RestClient, RestTestClient, `@ServiceConnection`, Jakarta, records for DTOs | `conventions` → Mandatory Rules |
| `@RestControllerAdvice`, Problem Details, `PagedModel` (never `Page`/`PageImpl`), `@Version`, `@Valid`, transactions, actuator probes | `conventions` → Code Quality Standards |
| Controller → Service → Repository layering (layered CRUD) | `spring-boot` → Architecture Patterns |
| Controller → handler → repository or event store, package rules (`style: cqrs`, `cqrs-event-sourcing`) | `conventions` → Architecture Decision; `event-driven` → `references/topology.md` |

## Signals
- Any Lombok annotation (`@Data`, `@Getter`, `@Setter`, `@RequiredArgsConstructor`, `@Slf4j`, `@Builder`, ...)
- `@Autowired` anywhere, test classes included (constructor injection; `conventions`)
- A Spring test class with constructor parameters while the module has neither `spring.test.constructor.autowire.mode=all` (`src/test/resources/junit-platform.properties` or `spring.properties`) nor `@TestConstructor(autowireMode = ALL)` on the class: the test fails with `ParameterResolutionException` (`conventions`)
- `Page` / `PageImpl` returned from a controller; `@EnableSpringDataWebSupport` on the application class (breaks `@WebMvcTest`)
- Controller using a repository directly, or a service returning an entity to the web layer (in a `style: cqrs` or `cqrs-event-sourcing` project a controller calls handlers, and that is not a finding)

## Outdated APIs not named in `conventions`
| Found | Use instead |
|-------|-------------|
| `WebSecurityConfigurerAdapter` | `SecurityFilterChain` bean |
| `@EnableWebSecurity` without `@Configuration` | add `@Configuration` |
| `spring-boot-starter-parent` below 4.x | 4.x |
| `WebClient` for blocking calls | `RestClient` (keep `WebClient` for reactive/streaming) |
| `@MockBean` / `@SpyBean` (removed in Spring Boot 4) | `@MockitoBean` / `@MockitoSpyBean` (`spring-boot` → `references/testing.md`) |
