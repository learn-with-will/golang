---
slug: generic-types-and-constraints
title: "Generic types and methods"
topic: generics-and-iterators
kind: task
summary: "Build union constraints with ~T, define generic structs like Box[T], and write Go 1.27 generic methods on concrete types."
goal: "Define union type constraints with ~, parameterize generic structs, and declare generic methods on concrete types in Go 1.27."
requires: [generics]
aliases: []
api: ["~T", "type Box[T any]", "func (l Label) Map[R any]"]
tags: [generics, constraints, methods, types]
related: [generics, slices-maps-and-iter]
---
## Why you need it

> **Key idea:** Define custom union constraints with **`|` and `~`** to support named numeric types, build generic containers like `Box[T]`, and use **Go 1.27 generic methods** on concrete types.

At Corner Café, money prices use a named type `type Cents int` so you never accidentally mix raw counts with cents. A constraint listing `int | int64` would reject `Cents` unless you include the `~` approximation operator.

Also, since **Go 1.27**, concrete types can declare **generic methods** with their own type parameters (while interfaces still cannot declare generic methods).

> **Approximation constraint (`~T`):** a constraint matching both type `T` itself and any custom defined type whose underlying type is `T` (such as `type Cents int`).

## Union constraints, `~T`, and generic structs

Write `type Number interface { ~int | ~int64 | ~float64 }` to accept built-in numbers and named types built on top of them, and parameterize structs with `[T any]`:

```go
// main.go
package main

import "fmt"

type Cents int
type Number interface{ ~int | ~int64 | ~float64 }

func Sum[T Number](vals []T) T {
	var total T
	for _, v := range vals {
		total += v
	}
	return total
}

type Box[T any] struct{ Items []T }

func (b *Box[T]) Add(v T) { b.Items = append(b.Items, v) }
```

```go
// main.go (continued)
type Label struct{ Text string }

func (l Label) Format[R any](fn func(string) R) R { return fn(l.Text) }

func main() {
	prices := []Cents{300, 475}
	fmt.Println("Total cents:", Sum(prices))
	var orders Box[string]
	orders.Add("Espresso")
	fmt.Println("Box:", orders.Items)
	lbl := Label{Text: "Latte"}
	fmt.Println("Length via generic method:", lbl.Format(func(s string) int { return len(s) }))
}
```

**Result:**

```text
Total cents: 775
Box: [Espresso]
Length via generic method: 5
```

> **You might think:** Methods on Go structs can never introduce their own type parameters.
>
> **Actually:** That restriction applied before Go 1.27. **Go 1.27** allows **concrete types** to declare generic methods like `func (l Label) Format[R any](...) R`, though **interfaces** still cannot declare generic methods.

## Try it

**Step 1.** Combine both `main.go` blocks into `main.go` and run `go vet .` and `go run .`.

**Step 2.** Remove `~` from `~int` in `Number` temporarily and re-run `go run .` to watch Go reject `[]Cents` because `Cents` is a distinct defined type.

**Step 3.** Restore `~int` and add a `var counts Box[int]` in `main()`, calling `counts.Add(2)` and printing `counts.Items`.

## Common mistakes

- **Omitting `~` in union constraints when callers pass named types like `type Cents int`.** Write `~int` so any defined type backed by `int` satisfies the constraint.
- **Forgetting type arguments when instantiating a generic struct (`var b Box`).** Generic structs always need explicit type arguments (`var b Box[string]`).
- **Trying to declare a generic method inside an `interface` definition.** In Go 1.27, generic methods are permitted on concrete types, not inside interfaces.

## Recap

- Use `|` and `~T` inside constraint interfaces to match underlying types such as `type Cents int`.
- Parameterize generic structs (`type Box[T any] struct`) and include `[T]` on their receiver (`(b *Box[T])`).
- Go 1.27 supports generic methods on concrete types (`func (l Label) Format[R any](...)`), though interfaces cannot declare them.

**You can now write generic types, constraints, and methods in Go 1.27.** Next, lesson 12.3 introduces the standard `slices`, `maps`, and `iter` packages.
