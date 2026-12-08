---
name: java-modern
description: Java 21+ rules for Spring Boot 4.x code - when to use records (DTOs, commands, events, never JPA entities), sealed types with pattern-matching switch, virtual threads (`spring.threads.virtual.enabled`) and their pinning pitfall, text blocks for SQL/JPQL, `List.getFirst()`. Use when writing or modernizing Java in a Spring Boot project, or when choosing between a record, a class and a sealed hierarchy.
---

# Java Modern Skill

Java 21+ is the baseline. The language features are known; this skill holds only the choices that matter in a Spring Boot codebase.

## When to Use
- Writing a DTO, command, event or result type (record or class?)
- Modeling a closed set of variants (sealed hierarchy + `switch`)
- Enabling or reviewing virtual threads
- Modernizing code that still uses pre-21 idioms

## Records
- **Use for:** request/response DTOs, commands, queries, events, projections, value objects. Immutable, `equals`/`hashCode` by components, no Lombok.
- **Never for JPA entities** (needs a no-arg constructor, mutable state, proxies). A record may be a `@Embeddable` only when the JPA provider supports it; check before using.
- Validate in the compact constructor or with Bean Validation on components (`@NotBlank String name`).
- Defensive copy of collections in the compact constructor: `items = List.copyOf(items)`.

```java
public record CreateOrderRequest(@NotNull Long customerId, @NotEmpty List<OrderLine> lines) {
    public CreateOrderRequest {
        lines = List.copyOf(lines);
    }
}
```

## Sealed Types and Pattern Matching
- Model a closed set of results, events or states as a `sealed interface` with record implementations; the compiler then checks that every `switch` is exhaustive.
- Prefer `switch` with patterns over `instanceof` chains. No `default` branch on a sealed type: a new variant must break the compile, not fall through silently.

```java
public sealed interface PaymentResult permits Paid, Declined, Pending {}
public record Paid(String transactionId) implements PaymentResult {}
public record Declined(String reason) implements PaymentResult {}
public record Pending(Instant retryAfter) implements PaymentResult {}

String message = switch (result) {
    case Paid p -> "Paid " + p.transactionId();
    case Declined d -> "Declined: " + d.reason();
    case Pending p -> "Retry after " + p.retryAfter();
};
```

- Guards: `case Declined d when d.reason().isBlank() -> ...`. Record deconstruction patterns: `case Paid(var id) -> ...`.

## Virtual Threads
- One property turns on virtual threads for request handling and `@Async` / task executors: `spring.threads.virtual.enabled: true`. Blocking JDBC and `RestClient` calls then scale without reactive code.
- **Pinning (Java 21):** a virtual thread blocked inside `synchronized` pins its carrier thread. Use `ReentrantLock` where a lock is held across blocking I/O.
- Do not pool virtual threads, and do not size a connection pool by thread count: the database connection pool is now the bottleneck, so keep its size deliberate.
- No `ThreadLocal` for large per-request state; use scoped data or pass it explicitly.
- Do not mix with WebFlux: virtual threads are the answer for blocking MVC code.

## Text Blocks
- Use for multi-line SQL, JPQL and JSON in tests; indentation is stripped relative to the closing `"""`.

```java
@Query("""
    SELECT o FROM Order o
    WHERE o.customerId = :customerId AND o.status = :status
    """)
List<Order> findByCustomerAndStatus(Long customerId, OrderStatus status);
```

## Collections
- `list.getFirst()` / `getLast()` / `reversed()` (Sequenced Collections) instead of `get(0)` / `get(size() - 1)`.
- `Stream.toList()` for an unmodifiable result; `Collectors.toList()` only when the caller mutates it.

## Quick Decision Guide

| Need | Use |
|------|-----|
| DTO, command, event, projection | `record` |
| JPA entity | class (no-arg constructor, mutable), never a record |
| Closed set of variants | `sealed interface` + records + exhaustive `switch` |
| Blocking I/O at scale | virtual threads via the property, `ReentrantLock` instead of `synchronized` around I/O |
| Multi-line SQL/JPQL/JSON | text block |
