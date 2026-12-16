# REST API Built for a UI (OpenAPI Contract)

Rules for an API whose web UI (or other client) is **generated from its OpenAPI contract**, for example a UI made from [crud-ui-blueprint](https://github.com/mmartofel/crud-ui-blueprint). The UI builds its client code, forms, validation, error messages and login from the contract and from the values listed here. The UI never works around the contract, so every rule below is a requirement.

**When it applies** (see the `conventions` skill, "REST API Built for a UI"): the user says the API backs a UI or generated clients; the project's `CLAUDE.md` / `AGENTS.md` names a UI; or the repo has `contract/openapi.json`, `docs/API-CONTRACT.md` or `docs/DEPLOY-CONVENTION.md`. The project's copies of these documents (taken unchanged from the UI template, never edited in the API repo) win over this file: `docs/API-CONTRACT.md` for the contract, `docs/DEPLOY-CONVENTION.md` for the deployment (section 11). A plain API does not load this file.

Examples use a resource `Person` (tag `Persons`, path `/api/persons`, realm `person`) and a `Task` with an optional `assignee` (a Person). Replace them with your resources. With `style: cqrs` or `cqrs-event-sourcing`, the aggregates in `scope` are **command resources**: section 12 says what changes for them.

## 1. Endpoints

- Base path `/api` (not `/api/v1`). The UI calls relative URLs and production serves UI and API from one origin: **no CORS configuration**.
- Five operations per resource; the method names become the operationIds and the names of the UI's generated hooks:

  | Method and path | Controller method | Success |
  |---|---|---|
  | `GET /api/persons` | `listPersons` | 200 `PagedModel` |
  | `GET /api/persons/{id}` | `getPerson` | 200 record |
  | `POST /api/persons` | `createPerson` | 201 record, `@ResponseStatus(HttpStatus.CREATED)` |
  | `PUT /api/persons/{id}` | `updatePerson` | 200 record |
  | `DELETE /api/persons/{id}` | `deletePerson` | 204, `@ResponseStatus(HttpStatus.NO_CONTENT)` |

- `{id}` is `Long` (`int64`). One `@Tag(name = "Persons")` per controller; `@SecurityRequirement(name = "bearer")`.
- Schemas per direction: `PersonResponse`, `PersonCreateRequest`, `PersonUpdateRequest`. Entities never appear.

## 2. OpenAPI Contract (springdoc 3)

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>${springdoc.version}</version> <!-- 3.x for Spring Boot 4 -->
</dependency>
<!-- spring-boot-maven-plugin with the build-info goal: BuildProperties and /actuator/info build.version -->
<!-- cyclonedx-maven-plugin: the SBOM behind /actuator/sbom, never proxied by the UI (supply-chain.md) -->
```

```yaml
springdoc:
  default-produces-media-type: application/json   # otherwise success responses are */*
  writer-with-default-pretty-printer: true
  writer-with-order-by-keys: true                  # stable file, readable diffs
```

```java
@Configuration
@SecurityScheme(name = "bearer", type = SecuritySchemeType.HTTP, scheme = "bearer", bearerFormat = "JWT")
public class OpenApiConfig {

    /** Resources other records point to; deleting them returns 409 {@code in-use} while referenced. */
    private static final Set<String> REFERENCED_PATHS = Set.of("/api/persons/{id}");

    /** The contract version is the Maven project version; the server URL is relative, so the file is stable. */
    @Bean
    OpenAPI openApi(BuildProperties build) {
        return new OpenAPI().info(new Info().title("Person API").version(build.getVersion()))
                .servers(List.of(new Server().url("/")));
    }

    /**
     * Problem Details error responses by convention: 400 and 409 on POST/PUT, 400 on list GETs, 404 on {id} paths,
     * 409 on DELETE of a referenced resource. @ApiResponse on methods would drop the generated success response.
     */
    @Bean
    OpenApiCustomizer problemResponses() {
        return openApi -> {
            openApi.getComponents().getSchemas().putAll(ModelConverters.getInstance(true).readAll(Problem.class));
            openApi.getPaths().forEach((path, item) -> item.readOperationsMap().forEach((method, operation) -> {
                if (method == HttpMethod.POST || method == HttpMethod.PUT) {
                    addProblem(operation, "400", "Invalid request; field errors in `errors` (code `not-found` for an unknown reference)");
                    addProblem(operation, "409", "Value already in use (`errors` with code `unique`) or stale `version` (no `errors`)");
                }
                if (method == HttpMethod.GET && !path.contains("{id}")) {
                    addProblem(operation, "400", "Invalid filter (field errors in `errors`) or sort");
                }
                if (path.contains("{id}")) {
                    addProblem(operation, "404", "Not found");
                }
                if (method == HttpMethod.DELETE && REFERENCED_PATHS.contains(path)) {
                    addProblem(operation, "409", "Still referenced by other records (`errors` with code `in-use`, no `field`)");
                }
            }));
        };
    }

    private static void addProblem(Operation operation, String status, String description) {
        Schema<?> problem = new Schema<>().$ref("#/components/schemas/Problem");
        operation.getResponses().addApiResponse(status, new ApiResponse().description(description)
                .content(new Content().addMediaType("application/problem+json", new MediaType().schema(problem))));
    }
}
```

Schema rules (the UI generates TypeScript types and Zod validation from them):

| Rule | How |
|------|-----|
| Always-present response fields are required (at least `id`, `version`) | `@Schema(requiredMode = REQUIRED)` |
| Server-set fields only in responses | `createdAt`/`updatedAt` as `Instant` (`@CreationTimestamp`/`@UpdateTimestamp`), `@Schema(accessMode = READ_ONLY)` |
| Enums | `UPPER_CASE` Java enum constants → `type: string, enum: [...]`; the UI shows translated labels |
| Dates | `LocalDate` → `format: date`, `Instant` → `format: date-time` |
| Required text | `@NotBlank @Size(min = 1, max = N)`: `@Size(max = N)` alone overwrites the `minLength: 1` of `@NotBlank` with `0`, and `@Schema(minLength = 1)` does not win |
| Patterns | `@Pattern` must be a valid JavaScript regex (the UI runs `new RegExp`): no `(?s)`, `(?i)`, possessive quantifiers, atomic groups, `\A`, `\Z`, `\z`, `\p{javaLowerCase}` |
| A rule Bean Validation cannot express | Custom constraint + matching `@Schema` keyword (e.g. `@MultipleOf("0.5")` with `@Schema(multipleOf = 0.5)`) + the same DB `CHECK` |
| Field with a default | `@Schema(defaultValue = "AVAILABLE")` in the request, the entity setter maps null to it (`Objects.requireNonNullElse`), the migration has the same `DEFAULT` |
| Version | `info.version` from `BuildProperties`; every contract change bumps the project version, a breaking change bumps MAJOR |

springdoc 3 pitfalls:
- Any `@ApiResponse` on a controller method (also through a meta-annotation) replaces the generated responses and the success response disappears; that is why errors are added in the `OpenApiCustomizer`.
- Manually registered schemas need `ModelConverters.getInstance(true)` (OpenAPI 3.1), or `"type": "object"` is missing.
- The success status comes from `@ResponseStatus`, not from the returned `ResponseEntity`: a create without `@ResponseStatus(CREATED)` is documented as 200.
- `Pageable` and filter records without `@ParameterObject` are documented as one object parameter.
- Without a fixed `servers` URL, a contract exported from a `RANDOM_PORT` test contains the random port and changes on every build.

**Export and CI.** An integration test writes `contract/openapi.json` on every `mvn clean verify`, first writing and then asserting, so a failing assertion still leaves the file to inspect:

```java
@Test
void exportOpenApiContract() throws Exception {
    String json = restTestClient.get().uri("/v3/api-docs").exchange()
            .expectStatus().isOk()
            .expectBody(String.class).returnResult().getResponseBody();
    Path file = Path.of("contract/openapi.json");
    Files.createDirectories(file.getParent());
    Files.writeString(file, json + System.lineSeparator());

    DocumentContext contract = JsonPath.parse(json);
    assertThat(contract.read("$.info.version", String.class)).isEqualTo(buildProperties.getVersion());
    assertThat(contract.read("$.paths['/api/persons'].post.operationId", String.class)).isEqualTo("createPerson");
    assertThat(contract.read("$.paths['/api/persons'].post.responses", Map.class)).containsKey("201");
    assertThat(contract.read("$.components.schemas.PersonCreateRequest.properties.firstName.minLength", Integer.class))
            .isEqualTo(1);
    assertThat(contract.read("$.components.schemas.PersonResponse.required", List.class)).contains("id", "version");
}
```

`SecurityConfig` permits `/v3/api-docs/**`. CI fails when the committed contract is out of date (`mvn -B verify`, then `test -z "$(git status --porcelain contract/)"`). The test needs Testcontainers: without Docker/Podman it is skipped and the contract is not regenerated.

## 3. Errors

RFC 9457 Problem Details (`application/problem+json`, schema `Problem` with `status` and `title` required), from the `ApiExceptionHandler` in `web.md`. Field errors go into `errors: [{field, code, message}]`, schema `FieldError` with `code` and `message` required.

- `code` is a documented string enum the UI translates. Use exactly this vocabulary and do not invent synonyms (`too-long`, `pattern`, ...); a constraint without its own code maps to `invalid`:

  | Code | Source |
  |---|---|
  | `required` | `@NotBlank`, `@NotNull` (an empty required text breaks `@NotBlank` and `@Size(min = 1)`: report only `required`) |
  | `email` | `@Email` |
  | `past` | `@Past` |
  | `unique` | unique constraint violation, by constraint name (409) |
  | `invalid` | every other constraint (`@Size`, `@Pattern`, `@Min`, `@Max`, ...), bad filter values |
  | `date-range` | cross-field rule, reported on the later field (`@DateRange` in `web.md`) |
  | `not-found` | unknown `<relation>Id` in a request (400) |
  | `in-use` | delete of a record that is still referenced (409, no `field`) |
  | `invalid-state` | command resources only: a command the aggregate's state does not allow (409, no `field`, section 12) |

  List them in `@Schema(allowableValues = ...)` on `FieldError.code`. A new code is a contract change: add it to the mapping, the enum, the README and the tests, and tell the UI team (it needs a translation).
- `message` is an English fallback only. `field` is absent only for record-level errors (`in-use`, `invalid-state`).
- Status codes the UI handles: 400 (field errors on the form), 401 (re-login), 403 ("no access"), 404 ("not found" page), **409 with `errors`** (field conflict, e.g. `unique`, or `in-use`), **409 without `errors`** (stale `version`: the UI offers a reload). Never return a stale-version 409 with `errors`.

Prepared errors for relations, rendered by `ResponseEntityExceptionHandler` without an extra `@ExceptionHandler`:

```java
/** 400: {@code field} references a record that does not exist. */
public static ErrorResponseException notFound(String field) {
    return problem(HttpStatus.BAD_REQUEST, "Referenced record does not exist", new FieldMessage(field, NOT_FOUND, "does not exist"));
}

/** 409: the record is still referenced by other records and cannot be deleted. */
public static ErrorResponseException inUse(String detail, String message) {
    return problem(HttpStatus.CONFLICT, detail, new FieldMessage(null, IN_USE, message));
}

private static ErrorResponseException problem(HttpStatus status, String detail, FieldMessage error) {
    ProblemDetail problem = ProblemDetail.forStatusAndDetail(status, detail);
    problem.setProperty("errors", List.of(error));
    return new ErrorResponseException(status, problem, null);
}
```

## 4. Updates and Concurrency

- Responses include `version`. `<Resource>CreateRequest` has no `id` and no `version`.
- `PUT` replaces the whole record: `<Resource>UpdateRequest` has the same fields and constraints as the create request plus a required `version` from the last read. Optional fields sent as `null` or left out are cleared (the UI leaves a cleared field out of the request); a field with a default gets the default again. Optional fields are therefore not typed nullable in the contract (no `"null"` in `type`).
- The service compares the request's `version` with the loaded entity and throws `ObjectOptimisticLockingFailureException` on mismatch (409 without `errors`); see `jpa-patterns`, Optimistic Locking. `PUT` uses `saveAndFlush`, so `version` and `updatedAt` in the response are current.

## 5. Lists, Search and Filters

- `GET /api/persons?q=&page=&size=&sort=` plus optional filters, each a separate, typed query parameter (enum, `format: date`, boolean, `int64` id). Never one generic filter expression. Response: `PagedModel` `{content, page: {number, size, totalElements, totalPages}}`.
- `q` is a free-text search over the fields the API chooses, with `LIKE` wildcards escaped (`data.md`, Specifications). An empty or missing filter means "no filter"; filters combine with AND; an invalid value returns 400 with a field error named after the parameter.

```java
/** Optional list filters, combined with AND. */
public record TaskFilter(
        @Parameter(description = "Case-insensitive search in title and description") String q,
        @Parameter(description = "Done or open tasks") Boolean done,
        @Parameter(description = "Exact priority") TaskPriority priority,
        @Parameter(description = "Id of the assigned person") Long assigneeId) {

    public Specification<Task> toSpecification() {
        List<Specification<Task>> specs = new ArrayList<>();
        if (q != null && !q.isBlank()) {
            specs.add(TaskSpecifications.search(q, "title", "description"));
        }
        if (done != null) {
            specs.add((root, query, cb) -> cb.equal(root.get("done"), done));
        }
        if (priority != null) {
            specs.add((root, query, cb) -> cb.equal(root.get("priority"), priority));
        }
        if (assigneeId != null) {
            specs.add((root, query, cb) -> cb.equal(root.get("assignee").get("id"), assigneeId));
        }
        return Specification.allOf(specs);
    }
}

// Controller
@GetMapping
public PagedModel<TaskResponse> listTasks(@ParameterObject @Valid TaskFilter filter, @ParameterObject Pageable pageable) {
    return new PagedModel<>(taskService.list(filter.toSpecification(), pageable));
}
```

## 6. Relations

- **Requests** reference a related record by id: `<relation>Id` (e.g. `assigneeId`), not required when the relation is optional and a plain `int64` (no nullable type): it is cleared like any optional field (section 4). An unknown id returns 400 with a field error on `<relation>Id`, code `not-found`.
- **Responses** embed a summary `<relation>: {id, label}` (both required), where `label` is the display name, so a list never needs one request per row:

  ```java
  /** Summary of a related record embedded in a response. */
  public record Reference(@Schema(requiredMode = REQUIRED) Long id,
                          @Schema(requiredMode = REQUIRED, description = "Display name") String label) {

      public static Reference of(Person p) {
          return p == null ? null : new Reference(p.getId(), p.getDisplayName());
      }
  }
  ```

- **Filter** on a relation: `<relation>Id` (the UI lists "tasks of this person" with it).
- **Delete** of a record that is still referenced: count the references and throw `inUse(...)` (409, `errors: [{code: "in-use", message}]`, no `field`); never cascade. The foreign key is `ON DELETE RESTRICT` as a backstop. Add the path to `REFERENCED_PATHS`.
- **Loading:** `@EntityGraph(attributePaths = "assignee")` on the repository's `findAll(Specification, Pageable)` and `findById` (`open-in-view` is off). Writes are `@Transactional` and map the response inside the transaction (`jpa-patterns`, "Writing a Record with a Relation").
- **Tests:** none → A, A → B and A → none, unknown id (400 `not-found`) and delete in use (409 `in-use`), in integration tests against the real database.

## 7. Security and Keycloak

The UI logs in against a Keycloak realm with Authorization Code + PKCE, and its setup (`crud-ui-init`) expects this shape. For realm `<realm>`:

- **Roles:** realm roles `<realm>-viewer` (read) and `<realm>-editor` (read and write). Reads need either role; writes need `<realm>-editor`.
- **Clients:**
  - `<realm>-ui`: public, standard flow only, PKCE `S256`, `rootUrl` `${authBaseUrl}`, redirect URIs `/*` and `http://localhost:5173/*`, post-logout redirect URIs `/*##http://localhost:5173/*`, web origins `+`. The relative URIs resolve to the host the request came through, so sign-in works on any generated Route or Ingress host with no realm change, and a foreign host is rejected.
  - `<realm>-api`: confidential, service account with `<realm>-editor`, for `client_credentials` smoke tests. Its secret is a placeholder (`${<REALM>_API_CLIENT_SECRET}`): a fixed demo value in `docker-compose.yml`, a random one in the cluster Secret `<project>-oidc-client` (key `client-secret`).
- **Demo users:** `viewer` with `<realm>-viewer`, `editor` with `<realm>-editor`. The UI's e2e tests log in as them. Their passwords are placeholders too (`${DEMO_VIEWER_PASSWORD}`, `${DEMO_EDITOR_PASSWORD}`). They default to the user name in Docker Compose and on clusters, and are set on the first deploy of a publicly reachable cluster.
- **Internationalization** on: `en` (default) and `pl`; the login page follows the UI's `ui_locales`.
- **One realm file** `deploy/base/realm.json`, imported with `--import-realm` by Docker Compose (Keycloak `start-dev`, volume `./deploy/base/realm.json:/opt/keycloak/data/import/realm.json:ro`) and by Kubernetes (`configMapGenerator` in `deploy/base/kustomization.yaml`, so a changed file rolls a new pod). It holds **no host and no secret value**: Keycloak substitutes the `${ENV}` placeholders at import. `--import-realm` skips an existing realm: after a change run `docker compose up -d --force-recreate keycloak`.
- **In a cluster** Keycloak runs with `KC_PROXY_HEADERS=xforwarded` and no `KC_HOSTNAME`. It gets no Route or Ingress of its own: the browser reaches the realm's public paths (`/realms/<realm>/`, `/resources/`) through the UI's host, whose nginx proxies them; the master realm and `/admin` stay private. Keycloak builds every URL, the token issuer included, from the host the browser used. A fixed `KC_HOSTNAME` or absolute redirect URIs break sign-in as soon as the Route gets a generated host.
- **Ports:** Keycloak 8080, API 8081 (`server.port: ${SERVER_PORT:8081}`), PostgreSQL 5432.

```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/actuator/health/**", "/actuator/info", "/v3/api-docs/**").permitAll()
                    .requestMatchers(HttpMethod.GET, "/api/**").hasAnyRole(VIEWER, EDITOR)
                    .requestMatchers("/api/**").hasRole(EDITOR)
                    .anyRequest().authenticated())
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(jwt -> jwt.jwtAuthenticationConverter(realmRoles())))
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(csrf -> csrf.disable())
            .build();
}

/** Maps Keycloak realm roles ({@code realm_access.roles}) to {@code ROLE_<role>} authorities. */
private static JwtAuthenticationConverter realmRoles() {
    JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(jwt -> {
        Map<String, Object> realmAccess = jwt.getClaimAsMap("realm_access");
        if (realmAccess == null || !(realmAccess.get("roles") instanceof List<?> roles)) {
            return List.of();
        }
        return roles.stream().map(role -> (GrantedAuthority) new SimpleGrantedAuthority("ROLE_" + role)).toList();
    });
    return converter;
}
```

The JWT is validated with `spring.security.oauth2.resourceserver.jwt.jwk-set-uri: ${JWK_SET_URI:http://localhost:8080/realms/<realm>/protocol/openid-connect/certs}`. In a cluster the Deployment builds `JWK_SET_URI` from the ConfigMap keys `KEYCLOAK_URL` (`http://keycloak:8080`) and `REALM`: `value: $(KEYCLOAK_URL)/realms/$(REALM)/protocol/openid-connect/certs`. It points inside the cluster. Do not derive it from the issuer: the issuer is the public UI host, which the API pod may not reach. When the API also checks `iss`, the public issuer is a single value (`OIDC_ISSUER`) set in the environment overlay, never in `base`.

## 8. Status Endpoints

The UI footer polls `/actuator/health` for the API status and reads `/actuator/info` for its running version, both without a token:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,sbom   # sbom needs a token (supply-chain.md)
  endpoint:
    health:
      show-components: always   # components (db, ...) without details
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState,db
```

`build-info` fills `/actuator/info` `build.version`, equal to the contract's `info.version`. An integration test asserts both answer without a token, `health` lists `db`, `build.version` equals `info.version`, and `/actuator/env` and `/actuator/sbom` return 401 (`testing-patterns`).

## 9. README "Connect a UI"

The README keeps a section with the values the UI's `crud-ui-init` asks for. Update it whenever a port, realm, client, user or role changes:

````markdown
## Connect a UI
`.env.local` of a crud-ui-blueprint UI for this API's local stack:
```
VITE_OIDC_AUTHORITY=http://localhost:8080/realms/<realm>
VITE_OIDC_CLIENT_ID=<realm>-ui
VITE_OIDC_ROLES_CLAIM=realm_access.roles
API_PROXY_TARGET=http://localhost:8081
CONTRACT_SOURCE=../<project>/contract/openapi.json
E2E_WRITER_USER=editor
E2E_WRITER_PASSWORD=editor
E2E_READER_USER=viewer
E2E_READER_PASSWORD=viewer
```
Read role `<realm>-viewer`, write role `<realm>-editor` (realm roles in `realm_access.roles`). The UI footer reads the
public `/actuator/health` (components) and `/actuator/info` (`build.version`).
````

## 10. Build Order and Definition of Done

Build order for a new API: copy `docs/API-CONTRACT.md` and `docs/DEPLOY-CONVENTION.md` from the UI template unchanged (crud-ui-blueprint's `docs/API-KICKSTART.md` also hands over a `CLAUDE.md` template); then the skeleton (`pom.xml` with `build-info` and actuator, `docker-compose.yml` with PostgreSQL and Keycloak and their healthchecks, `deploy/` as section 11 lays it out with `deploy/base/realm.json`, `skaffold.yaml`, `application.yml`, CI with the contract check and the overlay render), then the shared infrastructure (`SecurityConfig`, `OpenApiConfig`, `ApiExceptionHandler` with `Problem`/`FieldError`/`notFound`/`inUse`, `Reference`, the contract export test), then one resource at a time, referenced resources first (migration, entity, DTOs, filter, repository, service, controller, tests, README).

Done means:
1. `mvn clean verify` passes with the integration tests running, not skipped.
2. `contract/openapi.json` is regenerated, its `info.version` bumped, and part of the change.
3. Positive and negative tests; a relation change has an integration test.
4. The local API was smoke-tested with a `client_credentials` token from `<realm>-api` and the smoke data deleted. After the first deploy to a cluster, and after a change to `deploy/`, the same on the cluster: at least one write through the API's public entry (its Route, or `/api/` on the UI's host), with a token from the cluster's Keycloak (through the UI's host, or `kubectl port-forward svc/keycloak`). Pods that are Running and green health checks are not enough.
5. README updated: changelog, API and error tables, "Connect a UI".
6. A schema change also updates the demo data seed (`data.md`, Flyway, "Demo Data Seed"), so a fresh deploy still shows records in the UI.

## 11. Deployment (Kubernetes and OpenShift)

The API and the UI are separate repos, but they deploy as one application. They share one convention, `docs/DEPLOY-CONVENTION.md`. It lives in the UI template, every repo has an identical copy, and a change goes into all copies in the same session. When the project has the file, follow it; this section is its summary. Generic patterns (overlays, probes, PVC, Compose healthchecks) are in `cloud.md`.

- **Nothing in git names a cluster, host, registry, namespace or secret value.** The same files deploy to any cluster and namespace. What differs per environment comes from an environment overlay or a Skaffold flag.
- **Layout:** `deploy/base` (plain Kubernetes: PostgreSQL, Keycloak, the API, its ConfigMap, the realm `configMapGenerator`), `deploy/overlays/{local,openshift,kubernetes}`, `deploy/environments/example` (committed) and `deploy/environments/<env>` (git-ignored). Skaffold profiles: none (local, with port forwarding), `openshift`, `kubernetes`. See `cloud.md` for the `skaffold.yaml`.
- **Names:** the stack's dependencies use the fixed Service names `postgres` and `keycloak`, which the UI repo relies on (`http://<api>:8080`, `http://keycloak:8080`). The whole application is installed into **one namespace**, API repo first, then UI repo. Each `skaffold run` and `skaffold delete` covers only its own repo's objects.
- **Labels** on every Deployment, Service, Route and Ingress: `app.kubernetes.io/name`, `app.kubernetes.io/component` (`backend`, `database`, `auth`, `frontend`) and `app.kubernetes.io/part-of` (the same in every repo). Selectors stay `app: <name>`. `app.kubernetes.io/version` is set only at deploy time (`--label app.kubernetes.io/version=$(git rev-parse --short HEAD)`).
- **OpenShift Topology** (only in `overlays/openshift`): one metadata-only patch per Deployment (`topology-<app>.yaml`). It carries `app.openshift.io/runtime` (`spring`, `postgresql`; Keycloak has no console icon, so it gets `app.openshift.io/custom-icon`), `app.openshift.io/vcs-uri`, and `app.openshift.io/connects-to` arrows from each caller to what it calls. Each repo declares only its own arrows: API → `postgres`, `keycloak`. Check a new runtime value against the console's icon list; an unknown value silently shows a generic icon.
- **Secrets:** `base` references Secrets by name only: `postgres` (`database`, `username`, `password`), `keycloak-admin` (`username`, `password`), `<api>-oidc-client` (`client-secret`), `<api>-demo-users`. A Skaffold `before` deploy hook, `deploy/ensure-secrets.sh`, creates each missing Secret in the deploy's namespace and context (`$SKAFFOLD_NAMESPACES`, `$SKAFFOLD_KUBE_CONTEXT`). Real secrets get random values (`openssl rand -hex 16`). It **never changes an existing Secret**, because PostgreSQL keeps the password of its first start. An environment that manages its own Secrets creates them first, and the hook leaves them alone.
- **One public host,** the UI's. Its nginx proxies `/api/` and `/actuator/{health,info}` to the API, and `/realms/<realm>/` and `/resources/` to Keycloak. The API may have its own Route (no `spec.host`: OpenShift generates one) for Swagger UI and machine clients. Keycloak has none (section 7).
- **Checks:** CI renders every overlay and the example environment (`kustomize build`), and a `grep` of the rendered output finds no cluster domain, registry or namespace. `localhost` may appear only in the realm's development redirect.

## 12. CQRS and Event Sourcing (Command Resources)

For an aggregate inside the architecture block's `scope` (`style: cqrs` or `cqrs-event-sourcing`, `event-driven` skill) when the API is built for a UI. The UI's `docs/API-CONTRACT.md` section 11, "Command resources", is the contract; this section is how a Spring Boot API meets it. Aggregates outside `scope` stay CRUD resources (sections 1–6). Sections 2, 3, 5, 7, 8, 9, 10 and 11 apply to command resources too; this section replaces sections 1, 4 and the delete rule of 6 for them.

### Endpoints

| Method and path | Controller method | Success |
|---|---|---|
| `GET /api/orders` | `listOrders` | 200 `PagedModel` of `OrderResponse` |
| `GET /api/orders/{id}` | `getOrder` | 200 `OrderResponse` |
| `POST /api/orders` | `createOrder` | 201 `CommandResult`, `Location` header |
| `POST /api/orders/{id}/cancel` | `cancelOrder` | 202 `CommandResult` |
| `POST /api/deliveries/{id}/ship` | `shipDelivery` | 202 `CommandResult` |

- **Actions, not `PUT` or `DELETE`.** Every change after the create is a command named after what happens (`event-sourcing.md`, Command Endpoints). The path segment is kebab case and the method is `<action><Resource>`, which becomes the operationId. This holds for `style: cqrs` too: an edit of the data is an action like any other (`POST /api/orders/{id}/edit`, `editOrder`), and removing a record is an action that leaves it readable (`cancel`, `archive`), never a `DELETE`.
- Each action has its own request record, `<Action><Resource>Request` (`CancelOrderRequest`), with a required `version`. An action without input has only `version`. The create request is `<Resource>CreateRequest` and has no `version`.
- `CommandResult(id, version)`, both `@Schema(requiredMode = REQUIRED)`: the aggregate id and its version after the command. The create sets `Location` to `/api/orders/{id}` (`ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}")`).
- **Ids:** `UUID` for an event-sourced aggregate (springdoc writes `format: uuid`), `Long` for a CQRS aggregate kept in JPA. One type per resource. `Reference` (section 6) has the id type of the record it points to. When an API has both id types, add a second record `UuidReference(UUID id, String label)`: two records named `Reference` would collide in the contract's schema names.
- Command and query controllers carry the same `@Tag` (`Orders`), so the UI sees one resource.

### Read Model

`OrderResponse` has, all required, besides its own fields:

- `version`: the aggregate version of the last event the projection applied (`cqrs.md`, Projection; for Event Sourcing the stream version).
- `status`: a Java enum, so the contract has a string enum the UI translates.
- `allowedActions`: `List<String>`, the action path segments the **current user** may run in the current state, for example `["cancel", "pay"]`.

The server owns the state machine; the UI shows only what `allowedActions` lists. Keep the rule in one place that both sides use, next to the events (in `events` for separate services):

```java
/** Which actions each status allows. The aggregate enforces them; the query side lists them for the UI. */
public final class OrderActions {

    private static final Map<OrderStatus, List<String>> BY_STATUS = Map.of(
            OrderStatus.PLACED, List.of("pay", "cancel"),
            OrderStatus.PAID, List.of("ship", "cancel"),
            OrderStatus.SHIPPED, List.of("deliver"),
            OrderStatus.DELIVERED, List.of(),
            OrderStatus.CANCELLED, List.of());

    private OrderActions() {
    }

    public static List<String> allowed(OrderStatus status) {
        return BY_STATUS.get(status);
    }
}
```

The query handler maps the stored `status` and then filters by role: a user without `<realm>-editor` gets an empty list. `allowedActions` is computed at read time, never stored in the read model, because it depends on the user. A parameterized test runs every action against an aggregate in every status and asserts that the aggregate accepts exactly the ones `OrderActions` lists.

- **An action can depend on another aggregate.** Completing a payment also marks its order paid, so `complete` is allowed only while the order is `PLACED`. Give such a rule both statuses (`PaymentActions.allowed(PaymentStatus, OrderStatus)`). The query side loads the related statuses for the whole page in one query. The test runs every combination of the two statuses, and makes the same domain calls the command handler makes. A rule that lives only in a handler cannot be tested this way: move it into the aggregate (`order.acceptsRefund()`).
- **The read model's `version` and the command's must count the same way.** For Event Sourcing both are the stream's sequence number (0 for the creating event). With Axon, see `axon.md`, "Versions in Command Results".

### Relations Across Services

A command resource's response embeds its relations as `{id, label}` (section 6). With separate services, the label of a record another service owns (a person's name on an order) is not in this service's database:

- **Look it up when the response is built.** One call per relation and page to the owning service's list endpoint with an `ids` filter (`GET /api/persons?ids=1&ids=7&size=100`), passing the caller's bearer token on (a `ClientHttpRequestInterceptor` that copies `Authorization` from the current request).
- **Never copy the label into an event to save the call** when it is personal data: the event store is append-only, so the name could no longer be erased (`event-sourcing.md`, Personal Data). Copying is fine for values that are not personal and belong to the fact, like an item's name and price at the time of the order.
- **Keep reads working when the lookup fails.** An id the other service does not know (erased) or cannot answer for gets a generic label (`"Person 7"`). Catch `RestClientException` *and* `HttpMessageConversionException`: an answer the client cannot read is not a `RestClientException`, and would otherwise be a 500.
- **Read the list into your own record,** `record Page<T>(List<T> content)`, not into Spring Data's `PagedModel`, which Jackson cannot construct.

The integration tests mock these clients, so they cannot see the other service change. Add two tests:

- **Drift:** read the other service's exported contract (`../<service>/target/openapi.json`, built earlier in the reactor) and assert that every field of the client's records exists in the matching response schema, nested records included.
- **Wire format:** the real client, built on a `RestClient.Builder` bound to `MockRestServiceServer`, against a response body shaped like the other service's, plus the fallback on a 500.

### Errors

| Case | Response |
|---|---|
| Stale `version` (the client's version is not the current one, or a concurrent command appended first) | 409 **without** `errors` (section 3): the UI offers a reload |
| A rule the current state breaks (`DomainRuleException` in `event-sourcing.md`, or the CQRS handler's state check) | 409 with `errors: [{code: "invalid-state", message}]`, no `field`, the rule as `detail` |
| Unknown `<relation>Id` in a command | 400 `not-found` on that field (section 6), never 422 |
| Unknown `{id}` on an action | 404 |

Add `invalid-state` to the `FieldError.code` enum and to the codes table (section 3), next to a prepared error:

```java
/** 409: the command is not allowed in the aggregate's current state. */
public static ErrorResponseException invalidState(String detail) {
    return problem(HttpStatus.CONFLICT, detail, new FieldMessage(null, INVALID_STATE, detail));
}
```

In the `OpenApiCustomizer` (section 2), an action path documents 400, 404 and both 409 cases; the create documents 400 and 409.

### Eventual Consistency

- `OpenApiConfig` sets `info.description` to say which resources are eventually consistent: after a 201 or 202, a `GET` may still return the old version, or 404 right after a create. The UI reads until `version` reaches `CommandResult.version`.
- Never make a command wait for its projection to return a fuller response. With `transport: in-process` or a single service the read model may already be current; the contract is the same.

### Separate Services: One Origin, One Contract

With `topology: separate-services` the command and query services share paths, so the UI's single `/api` origin needs a router. Add a **gateway module** (`<project>-gateway`) with Spring Cloud Gateway Server Web MVC:

1. **Select the version first.** Pick the latest GA Spring Cloud release train whose compatibility list includes the project's Spring Boot version, and use the BOM `org.springframework.cloud:spring-cloud-dependencies` and the starter `spring-cloud-starter-gateway-server-webmvc`. Read the list from the train itself, not from version numbers: the default of `spring.cloud.compatibility-verifier.compatible-boot-versions` in that train's `spring-cloud-commons` (for example, 2025.1.x accepts Boot 4.0.x and 4.1.x, while 2026.0 targets 4.2). A train that does not list the Boot version fails at startup. Tell the user which train you selected and why. Take the route property names from that train's configuration metadata or reference: they changed between releases (`spring.cloud.gateway.server.webmvc.routes` in 2025.x).
2. **Routes:** `GET` on `/api/<command resources>/**` → query service, every other method on those paths → command service, `/api/<CRUD resources>/**` → the service that owns them. Upstream URIs come from configuration (`COMMAND_SERVICE_URL`, `QUERY_SERVICE_URL`, ...), never from code. The `Authorization` header passes through; every service stays a resource server with the `SecurityFilterChain` of section 7 (the gateway does not replace it).
3. **Forwarded headers.** The gateway sends `X-Forwarded-*` only to callers that match `spring.cloud.gateway.server.webmvc.trusted-proxies` (unset by default). Set it to the private and loopback ranges (the UI's nginx and the router inside the cluster), and give every service `server.forward-headers-strategy: framework`. Otherwise the `Location` of a create names the service's own host and port instead of the gateway's.
4. **Deployment:** the gateway takes the API's name in `deploy/` (the UI's nginx proxies `/api/` and `/actuator/{health,info}` to `http://<api>:8080`), and the services behind it have no Route or Ingress. Locally it listens on the API port the UI expects (`API_PROXY_TARGET`, section 9); the services move to the next free ports. Their new local defaults must not move them in the cluster: set `SERVER_PORT` in each service's ConfigMap to the port its Deployment and Service already use.
5. **Status endpoints:** the gateway's `/actuator/health` has one component per service behind it (a `HealthIndicator` that calls the service's `/actuator/health/readiness` with a short timeout, no details), so the UI footer can say which part is down. Leave them out of the gateway's readiness group, so one service down does not take the gateway out of its Service. Switch off Spring Cloud's own components, which would show up in the footer: `spring.cloud.discovery.enabled: false` and `management.health.refresh.enabled: false`. `/actuator/info` `build.version` is the project version, the same in every module.
6. **One contract.** Each service exports its own contract in its integration test (section 2) to `target/openapi.json`. The gateway module, built last in the reactor, has a test that merges them into `contract/openapi.json` at the root: `info` from the project (`info.version` = the project version, `info.description` with the consistency note), all `paths`, and `components.schemas`. It fails when one path and method comes from two services, or two services define the same schema name differently. Shared records (`Problem`, `FieldError`, `Reference`, `PageMetadata`) must come out identical: every service lists the **same** `FieldError.code` values, the union of the codes the whole API uses. CI checks the merged file as in section 2. The gateway serves it at `/v3/api-docs`: copy it into the jar in the `prepare-package` phase, after the tests regenerated it, or the jar holds the previous version.

With `topology: single-service` there is no gateway: one application, one contract, sections 2 and 7 unchanged.

### Tests

Besides the tests of `testing.md` and section 2:

- **Contract export:** `createOrder` has 201 and `cancelOrder` has 202, both with `CommandResult`; no `put` or `delete` under a command resource's path; `OrderResponse.required` contains `id`, `version`, `status` and `allowedActions`; `FieldError.code` lists `invalid-state`.
- **Integration:** a create returns 201 with `Location`; an action returns 202 and the read model reaches its version (Awaitility, `testing.md`); a stale version returns 409 without `errors`; an action the status does not allow returns 409 `invalid-state`; a viewer gets an empty `allowedActions` and 403 on a command.
- **Separate services:** a gateway test against stub HTTP servers (WireMock, or the JDK's `com.sun.net.httpserver.HttpServer` answering with its name, the method and the headers it got) asserts the method routing, that `Authorization` and `X-Forwarded-Host` reach the service, and the health components. `MockRestServiceServer` cannot stand in for them: the gateway proxies over real HTTP. Add the drift and wire-format tests of "Relations Across Services".
- **Smoke test the running stack** before reporting the API as done (section 10, Done 4): a token from `<realm>-api`, a create through the gateway, a read until the version arrives, a stale version and an `invalid-state`. The tests mock the services' clients of each other; this is where a mismatch between them shows.
- **Smoke test the cluster too,** after the first deploy and after every change to `deploy/` (section 10, Done 4): send **one command through the gateway** on the cluster (a create, then its read until the version arrives) and watch the gateway pod (`kubectl get pod` restarts, `kubectl top`). Reads and health checks alone pass when the command route is wrong. In order-management-cqrs-api, a gateway ConfigMap whose `COMMAND_SERVICE_URL` named the gateway itself sent every command around in a loop until the pod was OOMKilled. Its health check still reported the command service UP, because it checked the gateway too. In the same file the gateway's `image:` named no Skaffold artifact, so Skaffold never replaced it. Check both when the gateway is added: every `*_SERVICE_URL` names another Service, and every own image is an artifact in `skaffold.yaml`.

### Build Order Additions

After the shared infrastructure of section 10: `CommandResult`, `invalidState`, the actions rule per aggregate (`OrderActions`) and its parameterized test; with separate services, the gateway module and the merged contract before the first resource, so every resource is checked through it.
