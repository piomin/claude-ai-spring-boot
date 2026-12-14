# Hexagonal Architecture (DDD / Clean Architecture)

**When it applies** (see the `conventions` skill, "Architecture Decision"): the project's `CLAUDE.md` / `AGENTS.md` says `style: hexagonal`, or an existing project without an architecture block already has `domain` and `adapter/in/web` packages (such a project keeps its own names for the other packages; adapt the `ArchitectureTest`). Hexagonal combined with CQRS or Event Sourcing is **not supported**: those styles follow the `event-driven` skill.

## Packages

```
src/main/java/pl/piomin/services/
├── domain/              # model, value objects, invariants, domain exceptions, repository port interface
├── application/
│   ├── port/in/         # use case interfaces and command records
│   ├── port/out/        # outbound ports other than repositories (mail, HTTP clients, messaging)
│   └── service/         # services implementing the use cases
├── infrastructure/
│   └── persistence/     # <X>JpaEntity, Spring Data repository (<X>JpaRepository), persistence adapter, mapper
├── adapter/in/web/      # controller, request/response records, web mapper, Problem Details exception handler
└── config/              # @Configuration, @ConfigurationProperties
```

Adapters for `port/out` also live under `infrastructure/`.

## Dependencies

Dependencies point inward only.

| Layer | May use | Must not use |
|-------|---------|--------------|
| `domain` | the JDK | Spring, `jakarta.*`, Jackson, any other layer |
| `application` | `domain`, `@Service`, `@Transactional` | `adapter`, `infrastructure`, `jakarta.persistence`, Spring Data, Spring Web |
| `infrastructure` | `domain`, `application` ports | `adapter` |
| `adapter/in/web` | `application/port/in`, `domain` | `infrastructure`, JPA entities, Spring Data repositories (`Pageable` and `PagedModel` are allowed) |

## Rules That Change in Hexagonal Mode

Where this table differs from the `spring-boot` templates, `data.md`, `ui-contract.md` or `conventions`, this file wins.

| Rule | Layered CRUD | Hexagonal (wins) |
|------|--------------|------------------|
| `@Entity` | on the model class (Quick Start "Entity" template) | never on a domain class: a separate `<X>JpaEntity` plus a hand-written mapper in `infrastructure/persistence` |
| `@Version` and 409 | the service works on the entity | `@Version` stays on the JPA entity; the domain object carries a plain `version` copied by the mapper. The application service compares the command's `version` and throws the domain `StaleVersionException`; the persistence adapter saves with `saveAndFlush`, catches `ObjectOptimisticLockingFailureException` and throws the same exception; the exception handler returns 409 |
| Unique and foreign key violations | handled in the exception handler | the persistence adapter flushes and translates them, by constraint name, into domain exceptions |
| Flyway | `data.md` | unchanged |
| UI contract | `ui-contract.md` | unchanged: DTOs, `PagedModel`, operationIds and 409 live in `adapter/in/web` |
| Paged lists | service returns `Page` | the port returns its own page record (content and total) declared in `domain`; the controller builds the `PagedModel` |
| `@Transactional` | on services | on application services: `readOnly = true` at class level, `@Transactional` on mutating methods; never on domain classes, controllers or persistence adapters |
| `@Valid` / Bean Validation | request records and entities | web request records only; the domain enforces invariants in constructors and factories and throws domain exceptions, mapped to Problem Details |
| Requests and responses | the service takes and returns DTOs | the web adapter maps requests to command records (`application/port/in`) and builds responses from domain objects |

## Mapping

No Lombok and no mapping library: mappers are hand-written, one per boundary.

| Mapper | Owned by | Maps |
|--------|----------|------|
| Web mapper | `adapter/in/web` | request record → command; domain → response record |
| Persistence mapper | `infrastructure/persistence` | domain ↔ JPA entity, `id` and `version` included |

Keep mappers as final classes with static methods, so test slices need no extra beans.

## Use Case Example

```java
// domain/Product.java
public class Product {
    private final Long id;       // null until saved
    private final String name;
    private final BigDecimal price;
    private final Long version;  // null until saved

    private Product(Long id, String name, BigDecimal price, Long version) {
        if (name == null || name.isBlank()) {
            throw new InvalidProductException("Name is required");
        }
        if (price == null || price.signum() < 0) {
            throw new InvalidProductException("Price must not be negative");
        }
        this.id = id;
        this.name = name;
        this.price = price;
        this.version = version;
    }

    /** A new product. */
    public static Product create(String name, BigDecimal price) {
        return new Product(null, name, price, null);
    }

    /** A stored product, used by the persistence mapper. */
    public static Product restore(Long id, String name, BigDecimal price, Long version) {
        return new Product(id, name, price, version);
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public BigDecimal getPrice() {
        return price;
    }

    public Long getVersion() {
        return version;
    }
}

// domain/InvalidProductException.java
public class InvalidProductException extends RuntimeException {
    public InvalidProductException(String message) {
        super(message);
    }
}

// domain/ProductRepository.java
public interface ProductRepository {
    Product save(Product product);
}

// application/port/in/CreateProductCommand.java
public record CreateProductCommand(String name, BigDecimal price) {}

// application/port/in/CreateProductUseCase.java
public interface CreateProductUseCase {
    Product create(CreateProductCommand command);
}

// application/service/ProductService.java
@Service
@Transactional(readOnly = true)
public class ProductService implements CreateProductUseCase {
    private final ProductRepository products;

    public ProductService(ProductRepository products) {
        this.products = products;
    }

    @Override
    @Transactional
    public Product create(CreateProductCommand command) {
        return products.save(Product.create(command.name(), command.price()));
    }
}
```

The controller depends on `CreateProductUseCase`, never on `ProductService`.

## Pitfalls

- A controller injecting a repository or using a `JpaEntity`
- `@Entity`, `@JsonProperty` or `@NotBlank` on a domain class
- `@Transactional` on a controller or a persistence adapter
- The application layer returning a `JpaEntity`, or using Spring Data `Page`/`Pageable`
- A domain exception carrying an HTTP status: the mapping belongs to the exception handler
- Business rules in a controller or a mapper
- One class used as DTO, command and entity
- `@WebMvcTest` mocking a repository instead of the use case

## Tests

| Layer | Test |
|-------|------|
| `domain` | plain JUnit, no Spring, no mocks |
| `application` | JUnit with Mockito or fake ports, no Spring context |
| `infrastructure/persistence` | `@DataJpaTest` with `@Import` of the adapter and Testcontainers `@ServiceConnection`; include the stale `version` case |
| `adapter/in/web` | `@WebMvcTest` with `@MockitoBean` of the use case interface |
| Boundaries | `ArchitectureTest` |

Positive and negative cases in every layer (`conventions`).

## ArchUnit

```xml
<dependency>
    <groupId>com.tngtech.archunit</groupId>
    <artifactId>archunit-junit5</artifactId>
    <version>1.5.1</version> <!-- not managed by Spring Boot; use the latest release -->
    <scope>test</scope>
</dependency>
```

```java
/** Dependencies point inward only. */
@AnalyzeClasses(packages = "pl.piomin.services", importOptions = ImportOption.DoNotIncludeTests.class)
class ArchitectureTest {

    @ArchTest
    static final ArchRule domainHasNoFramework = noClasses()
            .that().resideInAPackage("pl.piomin.services..domain..")
            .should().dependOnClassesThat().resideOutsideOfPackages("java..", "pl.piomin.services..domain..");

    @ArchTest
    static final ArchRule applicationKnowsNoAdapters = noClasses()
            .that().resideInAPackage("pl.piomin.services..application..")
            .should().dependOnClassesThat().resideInAnyPackage(
                    "pl.piomin.services..adapter..", "pl.piomin.services..infrastructure..",
                    "jakarta.persistence..", "org.springframework.data..", "org.springframework.web..");

    @ArchTest
    static final ArchRule webKnowsNoPersistence = noClasses()
            .that().resideInAPackage("pl.piomin.services..adapter.in.web..")
            .should().dependOnClassesThat().resideInAnyPackage(
                    "pl.piomin.services..infrastructure..", "jakarta.persistence..",
                    "org.springframework.data.jpa..", "org.springframework.data.repository..");

    @ArchTest
    static final ArchRule persistenceKnowsNoWeb = noClasses()
            .that().resideInAPackage("pl.piomin.services..infrastructure..")
            .should().dependOnClassesThat().resideInAPackage("pl.piomin.services..adapter..");
}
```

Always write the base package in full (`pl.piomin.services..domain..`): `..domain..` alone also matches `org.springframework.data.domain`.

Check that the test report shows four tests: Surefire 3.5.3 runs no `@ArchTest` field and the build still passes. Keep the version Spring Boot manages (3.5.4 or later).

## Review Signals

For the `code-reviewer` agent, when the style is `hexagonal`.

| Signal in the diff | Severity | Rule |
|--------------------|----------|------|
| `domain` importing Spring, `jakarta.*`, Jackson or another layer (`@Entity`, `@JsonProperty`, `@NotBlank`) | Important | Dependencies |
| Controller injecting a repository or using a `JpaEntity` | Important | Dependencies |
| Application layer returning a `JpaEntity`, or using Spring Data `Page`/`Pageable` | Important | Dependencies |
| `ArchitectureTest` missing, a rule removed, or a rule weakened (narrower `that()`, shorter banned list, exclusions) | Important | ArchUnit |
| `@Transactional` on a controller, persistence adapter or domain class | Important | Rules That Change |
| Optimistic lock or constraint violation not flushed and translated in the persistence adapter | Important | Rules That Change |
| Domain exception carrying an HTTP status | Important | Pitfalls |
| Business rule in a controller or a mapper | Important | Pitfalls |
| One class used as DTO, command and entity | Important | Pitfalls |
| `@WebMvcTest` mocking a repository instead of the use case | Important | Tests |
| `controller`, `service` or `model` packages appearing next to the hexagonal layers | Important | Packages |

Do not flag the separate JPA entity and mappers as duplication: the style requires them.
