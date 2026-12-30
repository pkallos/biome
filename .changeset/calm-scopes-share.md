---
"@biomejs/biome": patch
---

Fixed lint rules such as [`noRedeclare`](https://biomejs.dev/linter/rules/no-redeclare/) and [`useNullishCoalescing`](https://biomejs.dev/linter/rules/use-nullish-coalescing/) missing problems when a function, class or type declaration is the only statement in a file, as in `function f<T, T>() {}`.
