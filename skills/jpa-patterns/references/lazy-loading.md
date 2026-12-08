# Lazy Loading

Fetch types, `LazyInitializationException` and how to load relations safely. Part of the `jpa-patterns` skill.

## Lazy Loading

### FetchType Basics

```java
@Entity
public class Order {

    // LAZY: Load only when accessed (default for collections)
    @OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
    private List<OrderItem> items;

    // EAGER: Always load immediately (default for @ManyToOne, @OneToOne)
    @ManyToOne(fetch = FetchType.EAGER)  // ⚠️ Usually bad
    private Customer customer;
}
```

### Best Practice: Default to LAZY

```java
// ✅ GOOD: Always use LAZY, fetch when needed
@Entity
public class Order {

    @ManyToOne(fetch = FetchType.LAZY)  // Override EAGER default
    private Customer customer;

    @OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
    private List<OrderItem> items;
}
```

### LazyInitializationException

```java
// ❌ BAD: Accessing lazy field outside transaction
@Service
public class OrderService {

    public Order getOrder(Long id) {
        return orderRepository.findById(id).orElseThrow();
    }
}

// In controller (no transaction)
Order order = orderService.getOrder(1L);
order.getItems().size();  // 💥 LazyInitializationException!
```

### Solutions for LazyInitializationException

**Solution 1: JOIN FETCH in query**
```java
// ✅ Fetch needed associations in query
@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.id = :id")
Optional<Order> findByIdWithItems(@Param("id") Long id);
```

**Solution 2: @Transactional on service method**
```java
// ✅ Keep transaction open while accessing
@Service
public class OrderService {

    @Transactional(readOnly = true)
    public OrderDTO getOrderWithItems(Long id) {
        Order order = orderRepository.findById(id).orElseThrow();
        // Access within transaction - lazy collection loads here
        int itemCount = order.getItems().size();
        return new OrderDTO(order, itemCount);
    }
}
```

**Solution 3: DTO projection (best for read-only)**
```java
// ✅ Avoid lazy loading entirely - query only what you need
public interface OrderRepository extends JpaRepository<Order, Long> {

    @Query("SELECT new pl.piomin.services.dto.OrderSummary(o.id, o.status, SIZE(o.items)) " +
           "FROM Order o WHERE o.id = :id")
    Optional<OrderSummary> findSummaryById(@Param("id") Long id);
}
```

### Disable Open Session in View

Spring Boot enables OSIV by default (and logs a warning at startup). It keeps the persistence context and a DB connection open until the response is written, so lazy loads in controllers or JSON serialization "work" while hiding N+1 queries.

```yaml
spring:
  jpa:
    open-in-view: false  # fetch what the response needs in the service layer
```

### Writing a Record with a Relation (OSIV off)

With `open-in-view: false`, a write that loads the record outside a transaction and then calls `save` merges a detached entity; a newly set `@ManyToOne` becomes an uninitialized proxy, and mapping the response throws `LazyInitializationException`. The change is already committed, but the client gets a 500, and its next save meets a stale version.

```java
@Transactional  // load, change, save and map in one persistence context
public TaskResponse update(Long id, TaskUpdateRequest request) {
    Task task = find(id);
    Person assignee = request.assigneeId() == null ? null : personRepository.findById(request.assigneeId())
            .orElseThrow(() -> unknownReference("assigneeId"));  // 400, not 404: the request is invalid
    checkVersion(task, request.version());
    task.replaceWith(request, assignee);
    return TaskResponse.from(repository.saveAndFlush(task));  // map inside the transaction
}
```

- Create, update and delete of a record with a relation are `@Transactional`, and the response is mapped inside the transaction.
- Read paths load the relation with `@EntityGraph(attributePaths = "assignee")` on `findById` and `findAll(Specification, Pageable)`, so a page does not issue one query per row.
- Test none → A, A → B and A → none against the real database (Testcontainers). A mocked `@WebMvcTest` never sees a JPA proxy, and A → B is the case that fails.

---
