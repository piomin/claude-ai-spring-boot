# Spring Boot Plugin for Claude Code (v1.4.0)

A Claude Code plugin with production-ready skills and agents for building Spring Boot 4.x / Java 21+ applications. Install the plugin and start generating your app — the skills and agents guide Claude to follow best practices for REST APIs with Problem Details errors, a selectable architecture style (layered CRUD, hexagonal, CQRS, or CQRS with Event Sourcing), JPA, Flyway database migrations, security, testing, cloud-native deployment, and Kubernetes.

## Installation

Install from Anthropic marketplace

```bash
claude plugin install spring-boot-template@piomin
```

Or install directly from repository

``` 
claude plugin marketplace add piomin/claude-ai-spring-boot
claude plugin install spring-boot-template@piomin
```

Then run Claude Code and type:
```shell
/plugin
```

To test locally during development:

```bash
claude --plugin-dir /path/to/claude-ai-spring-boot
```

### Using the skills with Codex

The skills in `skills/` use the open `SKILL.md` format (frontmatter with `name` and `description`, optional `references/` folder), so [OpenAI Codex](https://developers.openai.com/codex/skills) can load them without changes. The repo is also a Codex plugin (`.codex-plugin/plugin.json`) with a marketplace file (`.agents/plugins/marketplace.json`).

**As a plugin** (skills only, no agents):

```bash
codex plugin marketplace add piomin/claude-ai-spring-boot
```

Then restart Codex, open the Plugins Directory, choose the `piomin` marketplace and install `spring-boot-template`. Update later with `codex plugin marketplace upgrade piomin`.

**Or as plain skills.** Codex discovers skills in `.agents/skills` (per repository) and `$HOME/.agents/skills` (per user):

```bash
git clone https://github.com/piomin/claude-ai-spring-boot.git

# for all your projects
mkdir -p ~/.agents/skills
cp -r claude-ai-spring-boot/skills/* ~/.agents/skills/

# or for a single project
mkdir -p my-project/.agents/skills
cp -r claude-ai-spring-boot/skills/* my-project/.agents/skills/
```

Codex follows symlinks, so you can `ln -s` each skill folder instead of copying to get updates with `git pull`. Restart Codex if the skills do not show up, then run `/skills` or type `$` to pick one, or just describe the task and Codex selects a matching skill.

The `agents/` folder uses the Claude Code subagent format and is not loaded by the Codex plugin. Skills mention the `code-reviewer` and `security-engineer` agents as hand-offs; in Codex, ignore those references and apply the skill directly.

### Using the skills and agents with OpenCode

[OpenCode](https://opencode.ai) reads the same `SKILL.md` skills, and the agent definitions in `agents/` work in both tools: the frontmatter holds only `name`, `description` and `mode: subagent` (plus read-only settings for `code-reviewer`), and each agent inherits the model and tools you configure.

```bash
git clone https://github.com/piomin/claude-ai-spring-boot.git

# for all your projects
mkdir -p ~/.config/opencode/skills ~/.config/opencode/agents
cp -r claude-ai-spring-boot/skills/* ~/.config/opencode/skills/
cp claude-ai-spring-boot/agents/*.md ~/.config/opencode/agents/

# or for a single project
mkdir -p my-project/.opencode/skills my-project/.opencode/agents
cp -r claude-ai-spring-boot/skills/* my-project/.opencode/skills/
cp claude-ai-spring-boot/agents/*.md my-project/.opencode/agents/
```

OpenCode also discovers skills in `.agents/skills` and `.claude/skills`. Project rules go in `AGENTS.md` (OpenCode) or `CLAUDE.md` (Claude Code); the skills treat both the same.

## What's Included

### Agents (`agents/`)

Specialized agents that Claude Code can invoke for specific tasks:

| Agent | Purpose |
|-------|---------|
| `spring-boot-engineer` | Build Spring Boot 4.x apps with Problem Details errors, in the architecture style recorded for the project (layered CRUD by default, hexagonal, or CQRS and Event Sourcing with the `event-driven` skill); adds the OpenAPI contract rules when the API is built for a UI |
| `architect` | Turns a GitHub issue labeled `architect` into up to 8 small, ordered issues with implementation plans (uses `gh`, runs unattended, read-only on code), in the project's recorded architecture style |
| `code-reviewer` | Read-only review of a diff or branch: fixes the scope, loads the `conventions` and `code-quality` skills (and `event-driven` for a CQRS or event-sourced project), reports cited findings by severity |
| `kubernetes-specialist` | K8s deployments, probes, ConfigMap/Secret, Prometheus, Skaffold |
| `devops-engineer` | CI/CD pipelines, Paketo Buildpacks, Skaffold |
| `docker-expert` | Multi-stage Dockerfiles, Paketo Buildpacks, image optimization |
| `security-engineer` | Spring Security, OWASP, input validation, SSL Bundles |

### Skills (`skills/`)

Reusable knowledge that Claude loads contextually:

| Skill | What it teaches |
|-------|-----------------|
| `conventions` | The architecture decision for a new project (dialog, `## Architecture` block) and the mandatory project rules: No Lombok, constructor injection, RestClient, testing standards, conditional Flyway for relational databases, Problem Details, conditional OpenAPI contract rules for APIs built for a UI |
| `spring-boot` | Core Spring Boot development with 9 reference guides (web incl. Problem Details and paging, OpenAPI with springdoc 3, data incl. Flyway migrations, security, cloud, Spring AI 2.x, testing, hexagonal architecture, supply chain with SBOMs) |
| `code-quality` | Review checklist loaded on demand from 6 references (correctness, security, performance, Spring signals, REST semantics, code smells); points to `conventions` and other skills for project rules instead of repeating them |
| `event-driven` | CQRS and Event Sourcing with 6 reference guides: topology (separate command and query services, or a single service), CQRS (commands, queries, events, projections), Event Sourcing (PostgreSQL event store, aggregates rebuilt from events, upcasting, projections with checkpoints), Axon Framework, Kafka (transactional outbox, relay, consumers) or in-process events with Spring Modulith, testing |
| `review-triage` | How to answer review feedback (PR comments, reviews, bot findings) without implementing everything: verify each remark against the code, accept, partly accept, reject or defer it with a one-line reason, and report point by point |
| `testing-patterns` | JUnit 5, Mockito, MockMvc, RestTestClient, Testcontainers with @ServiceConnection, relation and status-endpoint integration tests, Podman |
| `java-modern` | Java 21+ choices for Spring Boot: records vs entities, sealed types with exhaustive switch, virtual threads and pinning, text blocks |
| `jpa-patterns` | JPA/Hibernate pitfalls (N+1, lazy loading), Hibernate 6/7, optimistic locking across HTTP requests, relation writes with OSIV off, schema drift |
| `logging-patterns` | Structured JSON logging, SLF4J, MDC, AI-friendly formats |

### Key Conventions

The plugin enforces these rules via the `conventions` skill:

- **Architecture decision** — asked once for a new project and recorded in its `CLAUDE.md` / `AGENTS.md` (see below)
- **No Lombok** — explicit constructors, getters/setters, `LoggerFactory.getLogger()`
- **Constructor injection** — never `@Autowired`, in production code and in tests; tests switch on Spring's constructor autowiring (`spring.test.constructor.autowire.mode=all` in `junit-platform.properties`)
- **RestClient** over RestTemplate/WebClient for blocking HTTP calls
- **RestTestClient** with `@AutoConfigureRestTestClient` for integration tests
- **Testcontainers** with `@ServiceConnection` (not `@DynamicPropertySource`)
- **Jakarta Persistence** (not `javax.persistence`)
- **Problem Details** (RFC 9457) for every error; **paged lists** as `PagedModel`; **optimistic locking** with `@Version` and 409
- **OpenAPI contract rules**, only when the API is built for a UI (see below)
- **Flyway** owns the schema (`ddl-auto: validate`) when the API persists to a Flyway-supported relational database; skipped for APIs without persistence, NoSQL-only APIs, or projects already using Liquibase
- **Maven** with `pl.piomin.services` group ID
- **SBOM** — every jar carries a CycloneDX SBOM, served by the `sbom` Actuator endpoint behind a token and published by CI (see below)
- **CI pipeline** — auto-detected from existing project config
- **Docker Compose** for local dependencies

### Cloud-Native Coverage

The `cloud.md` reference covers:

- Spring Cloud (Config Server, Eureka, Gateway, LoadBalancer) and built-in `@Retryable`/`@ConcurrencyLimit`
- Distributed tracing with OpenTelemetry (OTLP) and Micrometer Observation API
- Virtual Threads, HTTP Interface Clients (`@HttpExchange`), GraalVM Native Image
- Kubernetes: ConfigMap/Secret with `envFrom`, Prometheus annotations, startup/liveness/readiness probes, `preStop` hook, graceful shutdown
- TLS: cert-manager (Ingress TLS + pod-level mTLS), SSL Bundles with hot reload
- Config Tree for reading mounted secrets from files
- Paketo Buildpacks via `spring-boot:build-image`
- Skaffold with kustomize overlays (local, Kubernetes, OpenShift): no cluster, host, registry, namespace or secret in git
- Probes and a PVC for PostgreSQL and Keycloak deployed next to the API; Docker Compose healthchecks that work with Podman
- Demo data seeded by a Flyway callback into an empty database (`data.md`)

### Supply Chain (SBOM)

Every generated application ships a Software Bill of Materials, following the `supply-chain.md` reference:

- **CycloneDX in the jar.** `cyclonedx-maven-plugin` is declared without a version: `spring-boot-starter-parent` configures it to write `META-INF/sbom/application.cdx.json` (CycloneDX 1.6, with `purl`, version, hashes and licence for every runtime dependency) before packaging. In a multi-module build (CQRS with separate services), each service gets its own SBOM. `java -Djarmode=tools -jar app.jar sbom` prints it.
- **Actuator.** `/actuator/sbom` lists the SBOMs and `/actuator/sbom/application` serves the document. It is never public: it needs a token, or, without Spring Security, a management port that no Service or Route publishes. An integration test asserts the 401, and `SbomTest` checks the SBOM is generated.
- **CI** publishes the SBOM as a build artifact. A failing vulnerability scan of it is added only on request.
- **SPDX** 2.3 JSON is an opt-in Maven profile (`./mvnw -Pspdx package`), served as `/actuator/sbom/spdx`.
- **Images.** The application SBOM stays in the jar in any image; Paketo images also carry SBOMs of their layers (`pack sbom download <image>`).

Feed the SBOM to a scanner:

```bash
trivy sbom target/classes/META-INF/sbom/application.cdx.json        # Trivy
grype sbom:target/classes/META-INF/sbom/application.cdx.json        # Grype
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/actuator/sbom/application -o app.cdx.json   # from a running app
```

OWASP Dependency-Track takes the same file through its upload API or UI as a project BOM.

## Usage

After installing, describe what you want to build — Claude will use the skills and agents automatically:

```bash
cd my-project
claude
> "Build a REST API for managing orders with PostgreSQL"
```

In a new project, Claude first asks which architecture style to use (see "Architecture styles"); answer "Layered CRUD" for the classic controller, service and repository layout.

For a relational database like PostgreSQL, the generated app includes Flyway migrations in `src/main/resources/db/migration`, `ddl-auto: validate`, and Testcontainers tests that verify all migrations were applied. APIs without persistence or with NoSQL stores get no Flyway configuration.

### Architecture styles

For a **new project** (no build file yet), Claude asks which architecture style to use before it writes code, even when the prompt does not mention architecture. The questions come one at a time, with the default first:

| # | Question | Options | Asked when |
|---|----------|---------|------------|
| 1 | Architecture style | Layered CRUD / Hexagonal / CQRS / CQRS + Event Sourcing | always |
| 2 | Scope | Which aggregates or bounded contexts | style is CQRS or Event Sourcing |
| 3 | Topology | Separate command and query services / Single service | style is CQRS or Event Sourcing |
| 4 | Event transport | Apache Kafka / In-process events (Spring Modulith) | CQRS as a single service only |
| 5 | Read model store | PostgreSQL / another store | style is CQRS or Event Sourcing |
| 6 | Event store | PostgreSQL append-only table / Axon Framework | style is Event Sourcing |

The answer is written to the project's `CLAUDE.md` (or `AGENTS.md`) and followed in every later session without asking again:

```markdown
## Architecture
style: cqrs
scope: Order
topology: separate-services
transport: kafka
read-store: postgresql
```

- **Layered CRUD** (default) generates what the plugin generated before; the block is the single line `style: layered-crud`.
- **Hexagonal** (DDD / Clean Architecture) is recorded as the single line `style: hexagonal`: `domain`, `application`, `infrastructure/persistence`, `adapter/in/web` and `config` packages; a separate JPA entity with `@Version` and 409, joined to the domain by a hand-written mapper; `@Transactional` on use cases; an ArchUnit test for the boundaries. It is not combined with CQRS or Event Sourcing.
- **CQRS** loads the `event-driven` skill: command and query records with one handler each, a write side that keeps JPA, `@Version` and 409, read models updated from domain events, and a transactional outbox when events go through Kafka. Reads become eventually consistent: a query right after a command may return the old state.
  - *Separate services:* a Maven multi-module build with `<name>-events`, `<name>-command-service` and `<name>-query-service`, each service with its own database and Flyway migrations.
  - *Single service:* one module with `command`, `query`, `domain` and `projection` packages, and a test that keeps them extractable.
- **CQRS + Event Sourcing** stores events instead of the current state (`style: cqrs-event-sourcing`, `event-store: postgresql`):
  - an append-only `event_store` table owned by Flyway; a version conflict on append returns 409
  - aggregates without JPA: state is rebuilt from the events, and a command returns new events
  - events are never changed; an old event is read through an upcaster
  - projections track their position and can be rebuilt; no snapshots unless a load problem is measured
  - no personal data in events without an erasure strategy in the project's README
  - command endpoints return 201 or 202 with the aggregate id and its version
- **Axon Framework** (`event-store: axon`) replaces the hand-written event store, command dispatch and projection tracking. Claude first selects the Axon release that supports the project's Spring Boot version, tells you which one, and asks whether events go to Axon Server or to PostgreSQL. The code follows the Axon reference of that version.
- A prompt that already states the choices ("CQRS, single service, in-process events, PostgreSQL read model, for Order") gets a one-line confirmation instead of questions.
- An **existing project** without the block is layered CRUD (hexagonal when it already has `domain` and `adapter/in/web` packages) and is not asked, unless you request CQRS.

**CQRS or Event Sourcing for an API built for a UI** follows the UI's command resource rules (crud-ui-blueprint `docs/API-CONTRACT.md` section 11):

- **Writes are actions:** each one is a `POST /api/<resource>/{id}/<action>` that returns 202 `{id, version}`. There's no `PUT` or `DELETE`.
- **The read model** carries `version`, `status`, and `allowedActions` for the current user.
- **Errors:** a stale version gets 409, and a command the state doesn't allow gets 409 `invalid-state`.
- **Separate command and query services** sit behind a gateway, with one merged `contract/openapi.json`.

### APIs built for a UI

Some rules are **required only when the API is built for a UI** (or another client generated from its OpenAPI contract), for example a UI made from [crud-ui-blueprint](https://github.com/mmartofel/crud-ui-blueprint). Say so in your prompt ("the API backs a web UI generated from its OpenAPI contract") or in the project's `CLAUDE.md` / `AGENTS.md`. The `conventions` skill then loads `skills/spring-boot/references/ui-contract.md`, the single source of these rules:

- `/api` base path, same origin (no CORS), operationIds the UI's generated client relies on
- an OpenAPI contract generated by springdoc 3, exported to `contract/openapi.json` by a test and checked in CI, with `info.version` from the build
- Problem Details field errors with a fixed set of codes the UI translates, `PUT` with a required `version`
- typed list filters, relations as `{id, label}` summaries, 409 `in-use` instead of cascading deletes
- the Keycloak realm layout the UI logs in with (no host or secret in the realm file, sign-in through the UI's host on any cluster), public `/actuator/health` and `/actuator/info`, and a README "Connect a UI" section
- for CQRS / Event Sourcing: command resources (actions, `allowedActions`, `invalid-state`, a gateway and a merged contract for separate services)
- a `deploy/` layout shared with the UI repo (kustomize base and overlays for a local cluster, Kubernetes and OpenShift, Secrets created by a Skaffold hook), following the project's `docs/DEPLOY-CONVENTION.md` when it has one

Without a UI, none of this is required: the generated API keeps Problem Details, paging and optimistic locking, and skips the contract export.

You can also invoke skills and agents directly:

```bash
# Invoke a skill
> /spring-boot-template:jpa-patterns

# Use an agent
> @agent-spring-boot-template:code-reviewer
```

## Directory Structure

```
.
├── .agents/plugins/
│   └── marketplace.json
├── .claude-plugin/
│   └── plugin.json
├── .codex-plugin/
│   └── plugin.json
├── .github/
│   ├── scripts/validate.sh
│   └── workflows/publish-skills.yml
├── agents/
│   ├── architect.md
│   ├── code-reviewer.md
│   ├── devops-engineer.md
│   ├── docker-expert.md
│   ├── kubernetes-specialist.md
│   ├── security-engineer.md
│   └── spring-boot-engineer.md
├── skills/
│   ├── conventions/SKILL.md
│   ├── code-quality/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── api-contract.md
│   │       ├── correctness.md
│   │       ├── performance.md
│   │       ├── security.md
│   │       ├── smells.md
│   │       └── spring-conventions.md
│   ├── event-driven/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── axon.md
│   │       ├── cqrs.md
│   │       ├── event-sourcing.md
│   │       ├── kafka.md
│   │       ├── testing.md
│   │       └── topology.md
│   ├── java-modern/SKILL.md
│   ├── jpa-patterns/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── entity-design.md
│   │       ├── lazy-loading.md
│   │       ├── n-plus-one.md
│   │       ├── queries.md
│   │       └── transactions-and-locking.md
│   ├── logging-patterns/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── ai-friendly-logging.md
│   │       ├── legacy-setup.md
│   │       ├── mdc.md
│   │       └── slf4j-basics.md
│   ├── review-triage/SKILL.md
│   ├── spring-boot/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── ai.md
│   │       ├── architecture.md
│   │       ├── cloud.md
│   │       ├── data.md
│   │       ├── ui-contract.md
│   │       ├── security.md
│   │       ├── supply-chain.md
│   │       ├── testing.md
│   │       └── web.md
│   └── testing-patterns/
│       ├── SKILL.md
│       └── references/
│           ├── integration-tests.md
│           ├── parameterized-tests.md
│           └── slice-tests.md
├── README.md
└── LICENSE
```

## Evals

`evals/` holds behavioral tests of the plugin, run with `claude plugin eval`. Each case is a `prompt.md` plus `graders/*.md`; the graders are mechanical (a skill was or was not invoked, a generated file does or does not match a pattern), not model-judged.

| Case | Checks |
|------|--------|
| `trigger-endpoint` | A prompt to add a Spring Boot endpoint loads `conventions` or `spring-boot` |
| `trigger-unrelated` | A Python prompt loads none of the Spring skills |
| `rules-controller-and-test` | A generated controller and `@WebMvcTest` have no `@Autowired`, no Lombok, no `@MockBean`, constructor injection, `@MockitoBean` |
| `rules-sbom-pom` | A generated `pom.xml` declares `cyclonedx-maven-plugin` without a version, and `application.yml` exposes `sbom` |
| `rules-controller-and-test` | A generated controller and `@WebMvcTest` have no `@Autowired`, no Lombok, no `@MockBean`, constructor injection, `@MockitoBean`, and the test enables constructor autowiring with `@TestConstructor` (the case allows no other file) |

```bash
claude plugin eval . --no-publish --ablation with-without --runs 3 --max-cost-usd 5 --allow-tools Write Edit
```

Each run is a real model call: locally it counts against your Claude subscription's usage limit (about 0.15 USD of API-equivalent cost per case and run, as the report shows it). `--ablation with-without` repeats every case without the plugin, so the score delta shows what the skills add. The Plugin eval workflow runs it on pull requests that touch `skills/`, `agents/` or `evals/` (2 runs per case, no baseline) and manually with more runs or `with-without`. It authenticates with the repository secret `CLAUDE_CODE_OAUTH_TOKEN` (create the token with `claude setup-token`); pull requests from forks are skipped. Add a case when a rule is added or a skill misfires.

## Releases

Pushing a tag without a prefix, for example `1.4.0`, runs `.github/workflows/publish-skills.yml`. It checks the frontmatter of skills and agents and that the tag equals the version in both `plugin.json` files and in the README title, packs `skills/` and `agents/` into `skills.tar.gz`, pushes it as an OCI artifact to `quay.io/pminkows/claude-ai-spring-boot:<tag>` and creates a GitHub release. The workflow needs the repository secrets `QUAY_USERNAME` and `QUAY_PASSWORD` (a Quay robot account with write access to the repository). Run `.github/scripts/validate.sh` locally to do the checks before tagging.

```bash
# bump the version in both plugin.json files and in the README title, then
git tag 1.4.0 && git push origin 1.4.0
```

The artifact is what the [ai-software-factory](https://github.com/piomin/ai-software-factory) pipelines pull with `oras pull`.

## Blog Post

You can find a detailed explanation of this plugin in the post: [Claude Code Template for Spring Boot](https://piotrminkowski.com/2026/03/24/claude-code-template-for-spring-boot/).

## License

Apache License 2.0
