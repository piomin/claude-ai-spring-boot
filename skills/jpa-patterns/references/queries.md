# Query Best Practices

Derived queries, `@Query`, projections and pagination. Part of the `jpa-patterns` skill.

## Query Best Practices

### Pagination

```java
// ✅ Always paginate unbounded queries
public interface UserRepository extends JpaRepository<User, Long> {

    Page<User> findByActiveTrue(Pageable pageable);

    Slice<User> findByRole(String role, Pageable pageable);  // No COUNT query
}

// Usage
Page<User> page = userRepository.findByActiveTrue(
    PageRequest.of(0, 20, Sort.by("createdAt").descending())
);
```

### Spring Data Projections

```java
// Interface-based projection - fetches only declared fields
public interface UserNameOnly {
    String getFirstName();
    String getLastName();
}

public interface UserRepository extends JpaRepository<User, Long> {
    List<UserNameOnly> findAllByActiveTrue();
}
```

### Bulk Updates and Deletes

Bulk JPQL bypasses the persistence context, lifecycle callbacks, cascades and `@Version` checks.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("UPDATE Order o SET o.status = :status WHERE o.createdAt < :before")
    int archiveOlderThan(@Param("status") OrderStatus status, @Param("before") Instant before);
}
```

- `flushAutomatically` writes pending changes before the query; `clearAutomatically` detaches stale entities after it
- Call from a `@Transactional` service method
- Increment the version explicitly (`SET o.version = o.version + 1`) if concurrent writers rely on optimistic locking

---
