# Transactions and Optimistic Locking

Transaction boundaries and `@Version` across HTTP requests. Part of the `jpa-patterns` skill.

## Transaction Management

### Read-Only Optimization

```java
@Service
@Transactional(readOnly = true)  // Default for all methods
public class ProductService {
    private final ProductRepository repo;

    public ProductService(ProductRepository repo) {
        this.repo = repo;
    }

    public Page<ProductResponse> findAll(Pageable pageable) {
        return repo.findAll(pageable).map(ProductResponse::from);  // Read-only: skips dirty checking
    }

    @Transactional  // Override: read-write for mutations
    public ProductResponse create(ProductCreateRequest request) {
        var product = new Product();
        product.setName(request.name());
        product.setPrice(request.price());
        return ProductResponse.from(repo.save(product));
    }
}
```

### Self-Invocation Pitfall

```java
// ❌ BAD: @Transactional ignored on self-invocation
@Service
public class OrderService {

    public void processOrders(List<Long> ids) {
        for (Long id : ids) {
            processOrder(id);  // Calls via 'this', not proxy - no transaction!
        }
    }

    @Transactional
    public void processOrder(Long id) {
        // This @Transactional is ignored when called from processOrders()
    }
}

// ✅ GOOD: Extract to separate bean
@Service
public class OrderService {
    private final OrderProcessor processor;

    public OrderService(OrderProcessor processor) {
        this.processor = processor;
    }

    public void processOrders(List<Long> ids) {
        for (Long id : ids) {
            processor.processOrder(id);  // Calls via proxy
        }
    }
}

@Service
public class OrderProcessor {
    @Transactional
    public void processOrder(Long id) {
        // Transaction works correctly
    }
}
```

---

## Optimistic Locking

```java
@Entity
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private BigDecimal price;

    @Version
    private Long version;  // Hibernate checks this on update

    // getters/setters
}

// The client sends the version it read; compare it explicitly
@Service
public class ProductService {
    private final ProductRepository repo;

    public ProductService(ProductRepository repo) {
        this.repo = repo;
    }

    @Transactional
    public ProductResponse update(Long id, ProductUpdateRequest request) {
        Product product = repo.findById(id)
            .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Product " + id + " not found"));
        if (!request.version().equals(product.getVersion())) {
            throw new ObjectOptimisticLockingFailureException(Product.class, id);
        }
        product.setName(request.name());
        product.setPrice(request.price());
        return ProductResponse.from(repo.saveAndFlush(product));  // flushed: the response has the new version
    }
}
```

- `@Version` only protects the window between this transaction's read and its commit. Across HTTP requests, the client sends the `version` it read and the service compares it: Hibernate ignores a version set on a managed entity, so `product.setVersion(request.version())` does not detect a stale update.
- Do not wrap `save()` in `try/catch (OptimisticLockingFailureException)` inside a `@Transactional` method: the `UPDATE` runs at flush or commit, after the `try` block has ended. Let the exception propagate and map `ObjectOptimisticLockingFailureException` to 409 in the `@RestControllerAdvice` (Problem Details without `errors`, so a client can tell it from a field conflict).
- Return the entity's `version` in every response, and require it in the update request.

---
