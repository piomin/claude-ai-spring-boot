---
name: logging-patterns
description: Java logging best practices with SLF4J, structured logging (JSON), and MDC for request tracing. Includes AI-friendly log formats for AI coding assistant debugging. Use when user asks about logging, debugging application flow, or analyzing logs.
---

# Logging Patterns Skill

**Rule: JSON is the default log format.** Plain text logging is only for local development with `human-logs` profile. Production, CI/CD, and Kubernetes environments must use structured JSON.

## When to Use
- User says "add logging" / "improve logs" / "debug this"
- Analyzing application flow from logs
- Setting up structured logging (JSON)
- Request tracing with correlation IDs
- An AI coding assistant needs to analyze application behavior

---

## Reference Guide

| Topic | File | Load when |
|-------|------|-----------|
| AI-Friendly Logging | `references/ai-friendly-logging.md` | Logs will be read by an AI assistant or analyzed for application flow |
| Legacy setup | `references/legacy-setup.md` | The project is on Spring Boot older than 3.4 |
| SLF4J Basics | `references/slf4j-basics.md` | Choosing log levels, writing log statements, exceptions in logs |
| MDC | `references/mdc.md` | Adding correlation or user ids to every log line, async propagation |

## Quick Setup (Spring Boot 4.x)

### Native Structured Logging

Spring Boot 4.x has built-in JSON logging — no extra dependencies required.

```yaml
# application.yml — this is the REQUIRED default for every app
logging:
  structured:
    format:
      console: logstash    # or "ecs" for Elastic Common Schema

# Supported formats:
#   logstash - JSON (most common, compatible with ELK and OpenTelemetry Collector)
#   ecs      - Elastic Common Schema (native Elastic/Kibana integration)
#   gelf     - Graylog Extended Log Format
```

### OpenTelemetry Integration

When Micrometer Tracing is on the classpath, `traceId` and `spanId` are automatically included in every JSON log line. This allows OTel Collector to correlate logs with distributed traces.

```yaml
# application.yml — tracing + structured logging together
management:
  tracing:
    sampling:
      probability: 1.0

logging:
  structured:
    format:
      console: logstash
  pattern:
    level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
```

Output:
```json
{"@timestamp":"2026-01-29T10:15:30.123Z","level":"INFO","logger_name":"pl.piomin.services.OrderService","message":"Order created","traceId":"abc123def456","spanId":"789xyz","service.name":"order-service"}
```

The `traceId` field in JSON logs is the same trace ID visible in Jaeger, Tempo, or any OTel-compatible backend — enabling direct log-to-trace correlation.

### Profile-Based Switching

```yaml
# application.yml (default - JSON for AI/prod)
spring:
  profiles:
    default: json-logs

---
spring:
  config:
    activate:
      on-profile: json-logs
logging:
  structured:
    format:
      console: logstash

---
spring:
  config:
    activate:
      on-profile: human-logs
# No structured format = human-readable default
logging:
  pattern:
    console: "%d{HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"
```

**Usage:**
```bash
# Default: JSON (for AI, CI/CD, production)
./mvnw spring-boot:run

# Human-readable when needed
./mvnw spring-boot:run -Dspring-boot.run.profiles=human-logs   # -Dspring.profiles.active does not reach the forked JVM
```

---

## Quick Reference

| Pattern | Use |
|---------|-----|
| `LoggerFactory.getLogger(MyClass.class)` | Declare logger (no `@Slf4j`) |
| `log.info("msg {}", var)` | Parameterized logging |
| `log.error("msg {}", var, exception)` | Log with stack trace |
| `MDC.put("key", "value")` | Add context to all logs in thread |
| `MDC.clear()` | Clean up in `finally` block |
| `log.atInfo().addKeyValue("k", v).log("msg")` | Key-value pairs as JSON fields |
| `logging.structured.format.console: logstash` | Enable JSON (Spring Boot 4.x) |
| `kv("field", value)` | Structured argument (Logstash encoder) |
