---
type: regex
pattern: 'cyclonedx-maven-plugin</artifactId>\s*<version>'
match: not_contains
target: {source: file, path: pom.xml}
---
