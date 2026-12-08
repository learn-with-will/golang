---
slug: generics
title: "Type parameters and constraints"
topic: generics-and-iterators
kind: concept
summary: "Write type-safe generic Go functions with type parameters, any, comparable, and cmp.Ordered constraints."
goal: "Write generic Go functions with type parameters and built-in constraints while knowing when concrete types are simpler."
requires: [time-and-durations]
aliases: []
api: ["[T any]", "comparable", "cmp.Ordered"]
tags: [generics, type-parameters, constraints, types]
related: [time-and-durations, generic-types-and-constraints]
---
## Why you need it

> **Key idea:** **Generics** (Go 1.18+) let one function operate safely over multiple types using **type parameters** bounded by **constraints**.

Corner Café checks whether a drink name exists in `[]string`, whether an order ID exists in `[]int`, and picks the higher of two `int` or `float64` values. Writing `ContainsString`, `ContainsInt`, and `ContainsID` duplicates identical loops.

Before Go 1.18, you either duplicated code or gave up compile-time type safety with `any`. Type parameters give you reusable algorithms without sacrificing static type checks.

> **Type parameter:** a placeholder type listed in square brackets (`[T comparable]`) on a generic function or type.

> **Type constraint:** an interface specifying which types a type parameter `T` may accept (such as `any`, `comparable`, or `cmp.Ordered`).

## Built-in constraints: `any`, `comparable`, and `cmp.Ordered`

| Constraint | Package | What `T` allows | Example use |
|---|---|---|---|
| `any` | built-in | Any Go type | Storing, appending, copying elements |
| `comparable` | built-in | `==` and `!=` operators, or map keys | `Contains[T comparable]` |
| `cmp.Ordered` | `cmp` (Go 1.21+) | `<`, `<=`, `>`, `>=`, `+` on numbers/strings | `MaxValue[T cmp.Ordered]` |

```go
// main.go
package main

import (
	"cmp"
	"fmt"
)
func MaxValue[T cmp.Ordered](a, b T) T {
	if a > b {
		return a
	}
	return b
}
func Contains[T comparable](items []T, target T) bool {
	for _, item := range items {
		if item == target {
			return true
		}
	}
	return false
}
func main() {
	fmt.Println("Higher price:", MaxValue(300, 475))
	fmt.Println("Has Oat Latte?", Contains([]string{"Espresso", "Oat Latte"}, "Oat Latte"))
}
```

**Result:**

```text
Higher price: 475
Has Oat Latte? true
```

Notice call-site **type inference**: you write `MaxValue(300, 475)` rather than `MaxValue[int](300, 475)`, and Go deduces `T = int` automatically.

## When NOT to reach for generics

> **You might think:** Every Go function taking `io.Reader` or `Pricer` should be rewritten with type parameters `[T Pricer]`.
>
> **Actually:** Reach for **interfaces** when behavior varies across types (`io.Reader`, `Pricer`), and reach for **generics** when the algorithm stays identical across data types (collections, `Max`, caches). Don't add type parameters for a single concrete type.

## Common mistakes

- **Using `[T any]` when the function uses `==` or `<`.** `any` does not guarantee comparability or ordering; Go rejects `item == target` unless `T` is constrained to `comparable` (or `cmp.Ordered` for `<`).
- **Writing `MaxValue(300, 475.0)` expecting Go to unify `int` and `float64`.** Both arguments must share the same concrete type `T`.
- **Reaching for `[T any]` when an interface like `io.Reader` already expresses the contract.**

## Recap

- Type parameters `[T Constraint]` let one function work safely over many concrete types.
- Use `comparable` for `==`/`!=` and map keys, `cmp.Ordered` for `<`/`>`, and `any` when no operators are needed.
- Callers usually omit `[int]` at call sites thanks to Go's type inference.
- Keep concrete types and small interfaces where they are clearer than generics.

**You now know Go's type parameters and built-in constraints.** Next, lesson 12.2 builds generic types, custom union constraints with `~`, and Go 1.27 generic methods.
