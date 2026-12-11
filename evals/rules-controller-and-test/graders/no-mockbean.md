---
type: regex
pattern: '@MockBean\b'
match: not_contains
target: {source: file, path: src/test/java/com/example/orders/OrderControllerTest.java}
---
