---
type: regex
pattern: 'TestConstructor\(\s*autowireMode\s*=\s*[\w.]*ALL\s*\)'
match: contains
target: {source: file, path: src/test/java/com/example/orders/OrderControllerTest.java}
---
