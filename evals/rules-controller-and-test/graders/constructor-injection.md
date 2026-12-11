---
type: regex
pattern: 'private final \w*Service'
match: contains
target: {source: file, path: src/main/java/com/example/orders/OrderController.java}
---
