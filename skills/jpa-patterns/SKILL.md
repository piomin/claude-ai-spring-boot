---
name: jpa-patterns
description: JPA/Hibernate patterns and common pitfalls (N+1, lazy loading, transactions, queries). Use when user has JPA performance issues, LazyInitializationException, or asks about entity relationships and fetching strategies.
---

# JPA Patterns Skill

Best practices and common pitfalls for JPA/Hibernate in Spring applications.

## When to Use
- User mentions "N+1 problem" / "too many queries"
- LazyInitializationException errors
- Questions about fetch strategies (EAGER vs LAZY)
- Transaction management issues
- Entity relationship design
- Query optimization

---

## Quick Reference: Common Problems

| Problem | Symptom | Solution |
|---------|---------|----------|
| N+1 queries | Many SELECT statements | JOIN FETCH, @EntityGraph |
| LazyInitializationException | Error outside transaction | DTO projection, JOIN FETCH (not Open Session in View) |
| Slow queries | Performance issues | Pagination, projections, indexes |
| Dirty checking overhead | Slow updates | Read-only transactions, DTOs |
| Lost updates | Concurrent modifications | Optimistic locking (@Version), version from the client compared explicitly |
| Entity lost from `HashSet` after persist | `equals`/`hashCode` on generated id | Natural key, or id-based with constant `hashCode` |
| Stale entities after bulk update | Old values read in same transaction | `@Modifying(clearAutomatically = true)` |
| Schema drift | Entities and DB out of sync across environments | Flyway migrations + `ddl-auto: validate` (see `conventions`) |
| 500 after a successful update of a relation | `LazyInitializationException` on an uninitialized proxy | `@Transactional` write, map the response inside it |

---

## Reference Guide

| Topic | File | Load when |
|-------|------|-----------|
| N+1 Problem | `references/n-plus-one.md` | Many queries per request, a repository call or lazy collection access in a loop |
| Lazy Loading | `references/lazy-loading.md` | `LazyInitializationException`, choosing fetch strategy, projections instead of entities |
| Transaction Management, Optimistic Locking | `references/transactions-and-locking.md` | `@Transactional` placement, read-only transactions, stale `version` handling and 409 |
| Entity Design, Modern Hibernate Features | `references/entity-design.md` | Writing or reviewing an entity, equals/hashCode, relations, ids, Hibernate-specific features |
| Query Best Practices | `references/queries.md` | Writing repository queries, projections, bulk updates |

## Quick Decision Guide

| Situation | Solution |
|-----------|----------|
| N+1 in loop | JOIN FETCH or @EntityGraph |
| LazyInitializationException | JOIN FETCH in query or @Transactional on service |
| Read-only queries slow | `@Transactional(readOnly = true)` |
| Concurrent updates over HTTP | `@Version`, client sends `version`, compare, 409 on mismatch |
| Entity equality | `@NaturalId`, or id-based `equals` with constant `hashCode` |
| Bidirectional association | `add*`/`remove*` helper methods; `Set` for `@ManyToMany` |
| Bulk UPDATE/DELETE | `@Modifying(clearAutomatically = true, flushAutomatically = true)` |
| Lazy loads in web layer | `spring.jpa.open-in-view=false` |
| Unbounded result set | Pagination with `PageRequest` |
| Need only few columns | DTO projection or interface projection |
| Soft delete required | `@SoftDelete` |
| UUID primary key | `@GeneratedValue(strategy = GenerationType.UUID)` |
