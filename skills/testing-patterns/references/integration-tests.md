# Integration Tests and Testcontainers

`@SpringBootTest` with `RestTestClient` and a reusable Testcontainers setup. Part of the `testing-patterns` skill.

## Integration Tests (@SpringBootTest)

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureRestTestClient
@Testcontainers(disabledWithoutDocker = true)
@ActiveProfiles("test")
class ProductIntegrationTest {

    @Container
    @ServiceConnection
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:16-alpine");

    private final RestTestClient restTestClient;
    private final ProductRepository productRepository;
    private final Flyway flyway;
    private final JdbcTemplate jdbc;
    private final BuildProperties buildProperties;

    ProductIntegrationTest(RestTestClient restTestClient, ProductRepository productRepository, Flyway flyway, JdbcTemplate jdbc, BuildProperties buildProperties) {
        this.restTestClient = restTestClient;
        this.productRepository = productRepository;
        this.flyway = flyway;
        this.jdbc = jdbc;
        this.buildProperties = buildProperties;
    }

    @Test
    @DisplayName("Should apply all Flyway migrations")
    void migrationsApplied() {
        assertThat(flyway.info().current()).isNotNull();
        assertThat(flyway.info().pending()).isEmpty();
    }

    @Test
    @DisplayName("Should reject row violating DB constraint")
    void databaseRejectsNegativePrice() {
        // Migration defines CONSTRAINT ck_products_price CHECK (price >= 0)
        assertThatThrownBy(() -> jdbc.update(
                "INSERT INTO products (name, price, version) VALUES ('Widget', -1, 0)"))
            .isInstanceOf(DataIntegrityViolationException.class);
    }

    @BeforeEach
    void setUp() {
        productRepository.deleteAll();
    }

    @Test
    @DisplayName("Full CRUD flow works end-to-end")
    void crudFlow() {
        // Create
        var request = new ProductCreateRequest("Widget", new BigDecimal("10.00"));
        var created = restTestClient.post()
            .uri("/api/v1/products")
            .contentType(MediaType.APPLICATION_JSON)
            .body(request)
            .exchange()
            .expectStatus().isCreated()
            .expectBody(ProductResponse.class)
            .returnResult()
            .getResponseBody();

        Long id = created.id();

        // Read
        restTestClient.get()
            .uri("/api/v1/products/{id}", id)
            .exchange()
            .expectStatus().isOk()
            .expectBody(ProductResponse.class)
            .value(product -> assertThat(product.name()).isEqualTo("Widget"));

        // Delete
        restTestClient.delete()
            .uri("/api/v1/products/{id}", id)
            .exchange()
            .expectStatus().isNoContent();

        restTestClient.get()
            .uri("/api/v1/products/{id}", id)
            .exchange()
            .expectStatus().isNotFound();
    }

    // Only when the API is built for a UI (public /actuator/info, see conventions)
    @Test
    @DisplayName("Health and info are public; other Actuator endpoints are not")
    void statusEndpointsArePublic() {
        restTestClient.get().uri("/actuator/health").exchange()
            .expectStatus().isOk()
            .expectBody().jsonPath("$.components.db.status").isEqualTo("UP");
        restTestClient.get().uri("/actuator/info").exchange()
            .expectStatus().isOk()
            .expectBody().jsonPath("$.build.version").isEqualTo(buildProperties.getVersion());
        restTestClient.get().uri("/actuator/env").exchange()
            .expectStatus().isUnauthorized();
        restTestClient.get().uri("/actuator/sbom").exchange()   // lists every dependency: never public
            .expectStatus().isUnauthorized();
    }
}
```

What the integration tests cover besides CRUD (the last two only when the API is built for a UI, see `conventions`):
- **Relations:** none → A, A → B and A → none for every `@ManyToOne` the API lets a client change, against the real database. A → B is the case that fails with `LazyInitializationException` when the write is not `@Transactional`; a mocked `@WebMvcTest` cannot see it.
- **Referenced delete:** deleting a record that is still referenced returns 409, and the row is still there.
- **Stale version:** two updates with the same `version`; the second returns 409.
- **Contract export:** the test that writes `contract/openapi.json` (`spring-boot` skill, `references/ui-contract.md`).
- **Status endpoints:** `health` and `info` answer without a token, everything else under `/actuator` does not, `sbom` included. The SBOM itself has its own test, `SbomTest` (`spring-boot` skill, `references/supply-chain.md`).

Run them with `./mvnw clean verify`. With `@Testcontainers(disabledWithoutDocker = true)` they are skipped silently when Docker is not available, so check the test report shows them as run, not skipped. With Podman instead of Docker:

```bash
# macOS (podman machine); on Linux: unix:///run/user/$(id -u)/podman/podman.sock
export DOCKER_HOST=unix://$(podman machine inspect --format '{{.ConnectionInfo.PodmanSocket.Path}}')
export TESTCONTAINERS_RYUK_DISABLED=true
./mvnw clean verify
```

---

## Testcontainers Reusable Config

```java
@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfig {

    @Bean
    @ServiceConnection
    public PostgreSQLContainer postgresContainer() {
        return new PostgreSQLContainer("postgres:16-alpine");
    }
}

// Use with @Import
@SpringBootTest
@Import(TestcontainersConfig.class)
class AnyIntegrationTest {
    // ...
}
```

---
