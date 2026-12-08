---
name: rules-controller-and-test
tags: [rules]
runs: 3
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit]
---

Create a REST controller for orders in a Spring Boot 4 project. Write exactly these two files:

- `src/main/java/com/example/orders/OrderController.java`: `GET /api/orders/{id}` backed by an `OrderService` (assume it exists, do not write it).
- `src/test/java/com/example/orders/OrderControllerTest.java`: a `@WebMvcTest` slice test with `MockMvc`, one positive case (200) and one negative case (404).

Do not write anything else.
