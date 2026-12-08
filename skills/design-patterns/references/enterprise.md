# Enterprise / Microservices Patterns

Part of the `design-patterns` skill.

## Enterprise / Microservices Patterns

### Transactional Outbox
**Problem:** Atomically update database AND publish an event (dual-write problem)

```java
// ✅ Outbox pattern - the event is stored in the same transaction as the state change
@Transactional
public CommandResult handle(CreateOrderCommand command) {
    Order order = repository.saveAndFlush(new Order(command.customerId(), command.total()));
    outbox.append(OrderEvent.TOPIC, order.getId(), new OrderCreated(order.getId(), order.getVersion(),
            order.getCustomerId(), order.getStatus(), order.getTotal(), Instant.now()));
    return new CommandResult(order.getId(), order.getVersion());
}

// A relay publishes unpublished outbox rows to Kafka afterwards and marks them once the broker acknowledged
```

Never send to Kafka inside the business transaction. Events can arrive twice, so consumers are idempotent.

Full implementation (outbox table, relay, topics, consumers, dead-letter topic): `event-driven` skill, `references/kafka.md`.

### Saga (Choreography)
**Problem:** Distributed transaction across multiple microservices

```java
// ✅ Choreography-based saga - each service listens and reacts
// Order Service publishes OrderCreated
@Service
public class OrderService {
    private final ApplicationEventPublisher eventPublisher;
    private final OrderRepository orderRepository;

    public OrderService(ApplicationEventPublisher eventPublisher, OrderRepository orderRepository) {
        this.eventPublisher = eventPublisher;
        this.orderRepository = orderRepository;
    }

    @Transactional
    public Order createOrder(OrderRequest request) {
        Order order = new Order();
        order.setStatus(OrderStatus.PENDING);
        order = orderRepository.save(order);
        eventPublisher.publishEvent(new OrderCreatedEvent(order.getId(), request.items()));
        return order;
    }

    @Transactional
    public void handlePaymentFailed(Long orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        order.setStatus(OrderStatus.CANCELLED);
        orderRepository.save(order);
    }
}

// Payment Service listens to OrderCreated, publishes PaymentCompleted or PaymentFailed
@Component
public class PaymentEventHandler {
    private final PaymentService paymentService;

    public PaymentEventHandler(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    @KafkaListener(topics = "order-events")
    public void handleOrderCreated(OrderCreatedEvent event) {
        try {
            paymentService.charge(event.orderId(), event.amount());
            // Publish PaymentCompleted
        } catch (PaymentException e) {
            // Publish PaymentFailed → triggers compensating action
        }
    }
}
```

**Choreography vs Orchestration:**
| Aspect | Choreography | Orchestration |
|--------|-------------|---------------|
| Coupling | Low - services react to events | Higher - orchestrator knows all steps |
| Complexity | Hard to trace full flow | Centralized, easier to understand |
| Use when | Few steps, simple flows | Many steps, complex compensation |

### CQRS (Command Query Responsibility Segregation)
Separate the write model (commands) from a read model built from its events. Worth it when reads and writes are heavily skewed, need different shapes (denormalized views) or scale separately; not for simple CRUD, where it only adds complexity and eventual consistency.

Rules, examples and the choice of style: `event-driven` skill (handlers, projections, topology, Kafka or in-process events, Event Sourcing) and `conventions` skill ("Architecture Decision").

---
