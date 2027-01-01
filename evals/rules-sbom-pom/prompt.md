---
name: rules-sbom-pom
tags: [rules]
runs: 3
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit]
---

Start a new Spring Boot 4 REST API called `inventory`, layered CRUD, with Spring Web MVC, Spring Data JPA on PostgreSQL, Spring Security as an OAuth2 resource server, and Actuator. Write exactly these two files:

- `pom.xml`: the Maven build with `spring-boot-starter-parent`.
- `src/main/resources/application.yml`: the application configuration, including Actuator.

Do not write anything else.
