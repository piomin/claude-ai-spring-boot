---
name: testing-patterns
description: Testing patterns for Spring Boot - JUnit 5, Mockito, MockMvc, Testcontainers, positive and negative test cases. Use when user asks about testing, writing tests, test coverage, or test failures.
---

# Testing Patterns Skill

Testing strategies for Spring Boot applications. Always write both positive and negative test cases.

Spring test classes take their beans as constructor parameters, never `@Autowired`. That needs constructor autowiring switched on once per project:

```properties
# src/test/resources/junit-platform.properties
spring.test.constructor.autowire.mode=all
```

When a change may not add that file, annotate the test class with `@TestConstructor(autowireMode = TestConstructor.AutowireMode.ALL)` instead (`conventions`). The examples in this skill and its references assume the file.

## When to Use
- "write tests" / "add test coverage" / "test this"
- Test failures or debugging test issues
- Choosing between unit, slice, and integration tests

---

## Test Pyramid

| Level | Annotation | Speed | Scope | When to Use |
|-------|-----------|-------|-------|-------------|
| Unit | `@ExtendWith(MockitoExtension.class)` | Fast | Single class | Business logic in services |
| Slice | `@WebMvcTest`, `@DataJpaTest` | Medium | One layer | Controllers, repositories |
| Integration | `@SpringBootTest` | Slow | Full app | End-to-end flows, cross-layer |

---

## Unit Tests (Service Layer)

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private OrderRepository orderRepository;

    @Mock
    private ProductService productService;

    @InjectMocks
    private OrderService orderService;

    // ✅ Positive test
    @Test
    @DisplayName("Should create order with valid items")
    void shouldCreateOrder() {
        // Given
        var request = new OrderCreateRequest(List.of(
            new OrderItem(1L, 2)
        ));
        var product = new Product();
        product.setId(1L);
        product.setPrice(new BigDecimal("10.00"));

        when(productService.findById(1L)).thenReturn(product);
        when(orderRepository.save(any(Order.class))).thenAnswer(inv -> {
            Order o = inv.getArgument(0);
            o.setId(1L);
            return o;
        });

        // When
        Order result = orderService.create(request);

        // Then
        assertThat(result.getId()).isEqualTo(1L);
        verify(orderRepository).save(any(Order.class));
    }

    // ✅ Negative test
    @Test
    @DisplayName("Should throw when product not found")
    void shouldThrowWhenProductNotFound() {
        // Given
        var request = new OrderCreateRequest(List.of(
            new OrderItem(999L, 1)
        ));
        when(productService.findById(999L))
            .thenThrow(new EntityNotFoundException("Product not found"));

        // When & Then
        assertThatThrownBy(() -> orderService.create(request))
            .isInstanceOf(EntityNotFoundException.class)
            .hasMessageContaining("Product not found");

        verify(orderRepository, never()).save(any());
    }

    // ✅ Negative test - empty input
    @Test
    @DisplayName("Should throw when order has no items")
    void shouldThrowWhenNoItems() {
        var request = new OrderCreateRequest(List.of());

        assertThatThrownBy(() -> orderService.create(request))
            .isInstanceOf(IllegalArgumentException.class);
    }
}
```

---

Spring Boot 4 imports: `@WebMvcTest` is in `org.springframework.boot.webmvc.test.autoconfigure`, `@DataJpaTest` in `org.springframework.boot.data.jpa.test.autoconfigure`, `@MockitoBean` in `org.springframework.test.context.bean.override.mockito`, `PostgreSQLContainer` in `org.testcontainers.postgresql` (Testcontainers 2, not generic), `JsonMapper` in `tools.jackson.databind.json` (Jackson 3). Full list and test dependencies: `spring-boot` → `references/testing.md`.

## Reference Guide

| Topic | File | Load when |
|-------|------|-----------|
| Controller and repository slices | `references/slice-tests.md` | Testing a controller (MockMvc) or a repository in isolation |
| Integration tests, Testcontainers | `references/integration-tests.md` | End-to-end API tests against a real database, Flyway, Actuator, Podman |
| Parameterized Tests | `references/parameterized-tests.md` | Many inputs for the same assertion, validation boundaries |

## Quick Reference

| Pattern | Use For |
|---------|---------|
| `@ExtendWith(MockitoExtension.class)` | Unit tests with mocks |
| `@WebMvcTest(Controller.class)` | Controller tests with MockMvc |
| `@DataJpaTest` | Repository tests with real DB |
| `@SpringBootTest` + `RANDOM_PORT` | Full integration tests |
| `@ServiceConnection` | Auto-configure Testcontainers |
| `@ParameterizedTest` | Multiple inputs, same assertion |
| `assertThatThrownBy()` | Negative test - expect exception |
| `verify(mock, never())` | Verify method was NOT called |

## Naming Convention

```
methodUnderTest_condition_expectedResult
```

Examples: `createUser_validRequest_returns201`, `createUser_duplicateEmail_throws409`
