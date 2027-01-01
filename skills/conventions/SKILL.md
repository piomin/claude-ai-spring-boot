---
name: conventions
description: Spring Boot project conventions and mandatory rules. Load it before writing, editing or reviewing any Java or Kotlin code, test or build file in a Spring Boot, Java or Maven project (controllers, services, repositories, entities, tests, pom.xml), even for a single class, because generated code must follow these rules; and before a new Spring Boot project or REST API is generated - it asks for the architecture style (layered CRUD, hexagonal, CQRS, Event Sourcing) first. Enforces No-Lombok, constructor injection, RestClient, Flyway for relational databases, Problem Details errors, and other standards; adds OpenAPI contract rules when the API is built for a UI.
---

# Spring Boot Project Conventions

These conventions apply to ALL code generated or reviewed in the project. Follow them strictly.

## When to Use
- Generating or reviewing any Spring Boot, Java or Maven code in the project (the rules below always apply)
- Starting a new project or REST API: the Architecture Decision dialog comes first
- Building an API for a UI: the OpenAPI contract rules apply
- Not for how to implement a feature (`spring-boot`, `event-driven`) or what to flag in a review (`code-quality`)

## Architecture Decision

Decide the architecture style before generating any code. The decision is recorded once in the project's `CLAUDE.md` (`AGENTS.md` in Codex and OpenCode) and followed in every later session.

| Situation | Action |
|-----------|--------|
| New project: no build file (`pom.xml`, `build.gradle*`) and no architecture block | **Ask**, even when the prompt does not mention architecture |
| The prompt already states a choice | Skip that question, confirm the choice in one line, ask the remaining ones |
| The architecture block exists | Never ask again; follow it |
| Existing project without the block | Layered CRUD, or hexagonal when it already has `domain` and `adapter/in/web` packages; ask only when the user requests CQRS or Event Sourcing |

The architecture block is a `## Architecture` section that has a `style:` line. A `## Architecture` heading without `style:` is a description, not a decision.

**Who asks.** The dialog runs in the main conversation, one question at a time, with the default listed first. A subagent that is started without a decision does not ask and does not generate code: it stops and returns the question to the main conversation.

| # | Question | Options (default first) | Asked when |
|---|----------|-------------------------|------------|
| 1 | Architecture style | Layered CRUD / Hexagonal / CQRS / CQRS + Event Sourcing | always |
| 2 | Scope | Which aggregates or bounded contexts | style is CQRS or Event Sourcing |
| 3 | Topology | Separate command and query services / Single service | style is CQRS or Event Sourcing |
| 4 | Event transport | Apache Kafka / In-process events (Spring Modulith) | style is CQRS and topology is single service; separate services always use Kafka, and an event-sourced single service reads its event store directly |
| 5 | Read model store | PostgreSQL / another store named by the user | style is CQRS or Event Sourcing |
| 6 | Event store | PostgreSQL append-only table / Axon Framework | style is Event Sourcing |

With question 1, state the cost, one line per style:

> Hexagonal: more code: ports, a separate JPA entity and hand-written mappers.
> CQRS: a query right after a command may still return the old state (eventual consistency), and there is more code: commands, queries, handlers, events and projections.
> Event Sourcing adds event versioning: a published event is never changed, so every change to it needs a new version.

If the user picks layered CRUD or hexagonal, ask nothing else.

**CQRS or Event Sourcing for an API built for a UI** (see "REST API Built for a UI"): supported. The aggregates in `scope` become command resources of the UI contract: actions instead of `PUT` and `DELETE`, `allowedActions` in the read model, and a gateway in front of separate services (`spring-boot` skill, `references/ui-contract.md` section 12). Say this with the cost of question 1. The UI must support command resources (crud-ui-blueprint's `docs/API-CONTRACT.md` section 11).

**Axon Framework.** When the user picks it, the `event-driven` skill, `references/axon.md`, continues the dialog before any code: it selects the Axon version that fits the project's Spring Boot version, tells the user which one, and asks whether events are stored in Axon Server or in PostgreSQL.

**Record the decision** before generating code. Create the file if the project has none, and keep the rest of an existing file:

    ## Architecture
    style: cqrs-event-sourcing
    scope: Order, Payment
    topology: separate-services
    transport: kafka
    read-store: postgresql
    event-store: postgresql

| Key | Values |
|-----|--------|
| `style` | `layered-crud`, `hexagonal`, `cqrs`, `cqrs-event-sourcing` |
| `scope` | aggregate or bounded context names |
| `topology` | `separate-services`, `single-service` |
| `transport` | `kafka`, `in-process` (always `in-process` for an event-sourced single service) |
| `read-store` | `postgresql`, or the store the user named |
| `event-store` | Event Sourcing only: `postgresql`, `axon` (then also `axon-version`, `axon-event-store`: `axon-server` or `postgresql`, and with `postgresql` the `axon-storage-engine` and its licence) |

Layered CRUD is recorded as the single line `style: layered-crud` and hexagonal as the single line `style: hexagonal`, so a subagent or a later session does not ask again. Record a decision only after the dialog ran: an existing project without the block stays layered CRUD or hexagonal as it is, and gets no block added.

**What each style replaces.** Every rule in this skill applies to every style, except:

| Rule | Layered CRUD | Hexagonal | CQRS | CQRS + Event Sourcing |
|------|--------------|-----------|------|-----------------------|
| Layering and packages | Controller → Service → Repository (`spring-boot` skill, Architecture Patterns) | Controller → use case → repository port ← persistence adapter, in `domain`, `application`, `infrastructure`, `adapter/in/web` packages | Controller → handler → repository, in `command`, `query`, `domain`, `projection` packages | as CQRS; handlers use the event store, not a repository |
| `@Transactional(readOnly = true)` at service class level | applies | `readOnly = true` on application services, `@Transactional` on mutating methods; never on domain, controllers or persistence adapters | `@Transactional` on command handlers, `@Transactional(readOnly = true)` on query handlers | as CQRS |
| Request records | `<Resource>CreateRequest`, `<Resource>UpdateRequest` | `<Resource>CreateRequest`, `<Resource>UpdateRequest` in `adapter/in/web`, mapped to command records | command records (`Create<Resource>Command`, ...) | command records named after what the user does (`PayOrderCommand`) |
| What a write returns | the record (`<Resource>Response`) | the record (`<Resource>Response`), built in the web adapter | `CommandResult` with the id and the new `version`; only queries return `<Resource>Response` | as CQRS; 201 for a new aggregate, 202 for every other command |
| JPA entities with `@Version`, 409 on a lost update | applies | `@Version` on a separate `<X>JpaEntity`, the domain object carries a plain `version`; 409 | applies on the write side | no JPA on the write side; a version conflict on append to the event store is the 409 |
| Identity columns for ids | every table | every table; the id is generated on `<X>JpaEntity` and copied to the domain object | write side only; a read-model table takes its id from the events | none; an aggregate id is a `UUID` created by the application |

When the style is `cqrs` or `cqrs-event-sourcing`, load the `event-driven` skill and follow it. It holds the topology, the CQRS and Event Sourcing rules, Axon, Kafka and testing.

When the style is `hexagonal`, load the `spring-boot` skill, `references/architecture.md`, and follow it. Hexagonal combined with CQRS or Event Sourcing is not supported.

## Mandatory Rules

- **No Lombok** — write explicit constructors, getters, setters; use `LoggerFactory.getLogger()` for loggers
- **Constructor injection** — never `@Autowired`, not on fields, setters or in test classes; test classes take their beans as constructor parameters
- **Test constructor autowiring** — Spring resolves a test class's constructor parameters only when told to. Every project with tests has `src/test/resources/junit-platform.properties` containing `spring.test.constructor.autowire.mode=all`, created with the first test (add the line if the file already exists). When a change may not add that file, put `@TestConstructor(autowireMode = TestConstructor.AutowireMode.ALL)` (`org.springframework.test.context`) on the test class instead. Without either, JUnit fails with `ParameterResolutionException: No ParameterResolver registered for parameter`; the fix is the setting, never `@Autowired`
- **RestClient** over RestTemplate/WebClient for blocking HTTP calls
- **RestTestClient** with `@AutoConfigureRestTestClient` for integration tests
- **Testcontainers** with `@ServiceConnection` (not `@DynamicPropertySource`)
- **Jakarta Persistence** (not `javax.persistence`)
- **Jackson 3** (`tools.jackson`): inject `JsonMapper`, not `ObjectMapper`; `@JacksonComponent` replaces `@JsonComponent`; only `com.fasterxml.jackson.annotation` keeps its old package
- **Boot 4 starters**: `spring-boot-starter-webmvc` (not `-web`), `spring-boot-starter-aspectj` (not `-aop`), test starters `spring-boot-starter-<technology>-test`
- **Java records** for DTOs: `<Resource>Response`, `<Resource>CreateRequest`, `<Resource>UpdateRequest`; controllers never expose entities
- **Maven** for dependency management
- **Group ID**: `pl.piomin.services`
- **Artifact name** = parent directory name
- **Semantic versioning** from `1.0.0` — PATCH by default, MINOR for a backward-compatible feature, MAJOR for a breaking API change; every OpenAPI contract change bumps the version
- **Docker Compose** for local dependencies
- **SBOM** — declare `cyclonedx-maven-plugin` (version and setup come from `spring-boot-starter-parent`) in every deployable module, so the jar carries `META-INF/sbom/application.cdx.json`; expose the `sbom` Actuator endpoint, never publicly; CI publishes the SBOM as an artifact (`spring-boot` skill, `references/supply-chain.md`)
- **CI pipeline** — generate CI/CD config; detect existing CI setup (`.github/workflows/`, `.circleci/`, `.gitlab-ci.yml`) and match it, or default to a sensible choice
- **Tests** — always write both positive and negative test cases
- Update `README.md` on each new version

## Code Quality Standards

- Use latest Spring Boot 4.x and Java 21+
- `@Transactional(readOnly = true)` at service class level, `@Transactional` on mutating methods
- `@Valid @RequestBody` on all POST/PUT endpoints
- `@RestControllerAdvice` for global exception handling
- Return `ResponseEntity` with proper status codes (201 Created, 204 No Content)
- `@ConfigurationProperties` for type-safe config (no raw `@Value` for groups)
- `@HttpExchange` interfaces for declarative HTTP clients
- Virtual threads enabled by default (`spring.threads.virtual.enabled: true`)
- Problem Details enabled (`spring.mvc.problemdetails.enabled: true`); every error, including the catch-all 500, is RFC 9457 Problem Details, and the catch-all never returns the exception message
- List endpoints return `PagedModel`; never `Page`/`PageImpl`
- Optimistic locking with `@Version`; a lost update returns 409
- Graceful shutdown configured (`server.shutdown: graceful`)
- Actuator probes: permit `/actuator/health/**` (not only `/actuator/health`), so the `liveness`/`readiness` probes work behind security; every other Actuator endpoint, `sbom` included, needs a token or an unpublished management port

## REST API Built for a UI (OpenAPI Contract)

Decide first whether these rules apply. They are **required only when the API is built for a UI** (or another client) that is generated from its OpenAPI contract; they cost extra code and tests that a plain API does not need.

| Situation | Action |
|-----------|--------|
| The user says the API backs a web UI or generated clients; the project's `CLAUDE.md` / `AGENTS.md` names a UI (e.g. a `crud-ui-blueprint` UI); the repo has `contract/openapi.json`, `docs/API-CONTRACT.md` or `docs/DEPLOY-CONVENTION.md` | **Load the `spring-boot` skill, `references/ui-contract.md`, and follow it** |
| Service-to-service API, internal API, or no client is generated from the contract | **Optional** - the general rules above are enough; use a rule from `ui-contract.md` only when the user asks for it |
| Unsure | Ask once whether a UI or generated client will consume the API |

`references/ui-contract.md` is the single source of these rules: `/api` base path without CORS, operationIds, the springdoc 3 contract exported to `contract/openapi.json` and checked in CI, the fixed `FieldError` codes, `PUT` with a required `version`, filters, `Reference {id, label}` relations, Keycloak realm layout, public `health`/`info`, the README "Connect a UI" section, the deployment shared with the UI repo (`deploy/` overlays, no host or secret in git), and, for CQRS or Event Sourcing, command resources (section 12). Where it differs from the defaults above (e.g. `/api` instead of `/api/v1`), it wins; the project's own copies of `docs/API-CONTRACT.md` and `docs/DEPLOY-CONVENTION.md` win over both.

## Relational Database Schema (Flyway)

Decide first whether Flyway applies:

| Situation | Action |
|-----------|--------|
| JDBC/JPA with a Flyway-supported relational database (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, DB2, H2, ...) | **Use Flyway** |
| Project already uses Liquibase | Keep Liquibase, do not add Flyway |
| No persistence, NoSQL only (MongoDB, Redis, Cassandra, Elasticsearch), or a database Flyway does not support | **Skip Flyway** - no dependency, no `db/migration`, no `spring.flyway.*` |

When Flyway applies:

- Flyway owns the schema (`src/main/resources/db/migration`); Hibernate only validates it (`spring.jpa.hibernate.ddl-auto: validate`). Never use `update`/`create` outside tests
- Dependencies: `spring-boot-starter-flyway` plus the database module (e.g. `flyway-database-postgresql`)
- `application.yml`: `ddl-auto: validate`, `open-in-view: false`, and the database in the readiness probe (`management.endpoint.health.group.readiness.include: readinessState,db`). Flyway defaults need no `spring.flyway.*` keys (exception: a CQRS single service with `command` and `query` schemas sets `spring.flyway.schemas`, see the `event-driven` skill)
- IDs are standard identity columns mapped with `GenerationType.IDENTITY`: `GENERATED BY DEFAULT AS IDENTITY` (PostgreSQL, Oracle, DB2, H2), `AUTO_INCREMENT` (MySQL/MariaDB), `IDENTITY` (SQL Server); not `SERIAL`/`BIGSERIAL`
- Never edit an applied migration; every change is one new file `V<n>__<description>.sql`
- Every entity change ships with its migration in the same commit
- A new `NOT NULL` column gets a `DEFAULT` or a backfill, so existing rows keep working
- Name constraints and indexes explicitly (`pk_`, `uk_`, `ck_`, `fk_`, `ix_`); index every foreign key column; a unique constraint the API reports as a 409 conflict is referenced by name from the exception handler
- Column `DEFAULT`s match entity defaults; validation rules get a matching DB `CHECK`
- Integration tests use Testcontainers with the production database and assert that all migrations were applied

Details and examples: `spring-boot` skill, `references/data.md` (Database Migrations).
