# SLF4J Basics

Logger declaration, levels and parameterized messages. Part of the `logging-patterns` skill.

## SLF4J Basics

### Logger Declaration

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Service
public class OrderService {
    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    // use `log` directly for logging
}
```

### Parameterized Logging

```java
// ✅ GOOD: Evaluated only if level enabled
log.debug("Processing order {} for user {}", orderId, userId);

// ❌ BAD: Always concatenates
log.debug("Processing order " + orderId + " for user " + userId);

// ✅ For expensive operations
if (log.isDebugEnabled()) {
    log.debug("Order details: {}", order.toDetailedString());
}
```

### Exception Logging

```java
// ✅ GOOD: Pass exception as last argument
try {
    processOrder(order);
} catch (PaymentException e) {
    log.error("Payment failed for order {}", order.getId(), e);
}

// ❌ BAD: Loses stack trace
log.error("Payment failed: " + e.getMessage());

// ❌ BAD: Exception in placeholder (toString only)
log.error("Payment failed for order {}: {}", order.getId(), e);

// ❌ BAD: No context - useless when reading logs later
log.error("Error occurred", e);

// ✅ GOOD: Key-value pairs become separate JSON fields (SLF4J 2 fluent API)
log.atError()
    .addKeyValue("orderId", orderId)
    .addKeyValue("step", "payment")
    .setCause(e)
    .log("Order processing failed");
```

### Log Once, at the Boundary

```java
// ❌ BAD: Log-and-rethrow - the same stack trace appears once per layer
try {
    paymentClient.charge(order);
} catch (PaymentException e) {
    log.error("Payment failed", e);
    throw e;
}

// ✅ GOOD: Wrap with context and rethrow, no log
try {
    paymentClient.charge(order);
} catch (PaymentException e) {
    throw new OrderProcessingException("Payment failed for order " + order.id(), e);
}
```

The `@RestControllerAdvice` handler (or message listener / scheduled job) that ends the flow logs the exception once. Expected business errors (404, validation) are `WARN` or `DEBUG` without stack trace; only unexpected failures are `ERROR` with the throwable.

### What NOT to Log

```java
// ❌ NEVER
log.info("Login user={} password={}", username, password);  // credentials
log.debug("Calling API with token {}", jwt);                 // tokens, API keys, session IDs
log.info("Payment card={}", cardNumber);                     // full card number / CVV
log.info("Created customer {}", customer);                   // toString() may dump email, address, IBAN

// ✅ Identify, don't expose
log.info("Login attempted userId={}", userId);
log.info("Payment authorised cardLast4={}", last4);
log.info("Created customer customerId={}", customer.id());
```

- Sensitive: passwords, secrets, tokens, `Authorization`/`Cookie` headers, card data, national IDs, health data, PII (email, phone, address, birth date)
- Records print every component in `toString()` - log the ID or override `toString()` for records carrying PII
- Don't log full request/response bodies in production

### Log Levels Guide

| Level | When to use |
|-------|------------|
| `ERROR` | Something broke — action needed. Failed payment, unrecoverable state |
| `WARN` | Something unexpected but handled. Retry succeeded, fallback used |
| `INFO` | Business events. Order created, user logged in, job completed |
| `DEBUG` | Technical details. SQL queries, HTTP requests, cache hits |
| `TRACE` | Verbose internals. Method entry/exit, loop iterations |

---
