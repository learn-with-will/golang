---
slug: pointers
title: "Pointers and passing by value"
topic: functions-and-pointers
kind: concept
summary: "Understand pass-by-value in Go, take addresses with &, dereference with *, and allocate pointers with new(expr)."
goal: "Use Go pointers to mutate caller values safely while avoiding nil pointer dereferences."
requires: [variadic-closures-and-defer]
aliases: []
api: ["&x", "*p", "new(expr)"]
tags: [pointers, memory, values, basics]
related: [variadic-closures-and-defer, defining-structs]
---
## Why you need it

> **Key idea:** Go always passes arguments **by value**; pass a **pointer** (`*T`) when a function must modify the caller's variable or avoid copying large data.

At Corner Café, a discount function needs to subtract `200` cents from the customer's actual bill—not from a thrown-away copy.

Go gives you pointers with `&` and `*` while leaving out risky C-style pointer arithmetic. Understanding pointers now prepares you for struct methods in Chapter 7.

> **Pointer:** a value that holds the memory address of another variable (`*T` points to a value of type `T`).

## Values versus pointers

> **You might think:** Passing a variable to a Go function lets that function change the caller's variable directly.
>
> **Actually:** Go copies every argument into the function's parameter. Unless you pass a pointer (`&bill`), the caller's `bill` never changes.

| Operator or built-in | Meaning | Example |
|---|---|---|
| `&bill` | Address-of: creates a `*int` pointing to `bill` | `applyDiscount(&bill, 200)` |
| `*total` | Dereference: reads or writes the value at `total` | `*total -= off` |
| `new(150)` | Allocates an `int` initialized to `150` and returns `*int` (Go 1.26+) | `tip := new(150)` |

Notice `new(expr)` in **Go 1.26+** lets you allocate and initialize a pointer in a single expression, alongside `new(T)` which allocates a zeroed `*T`.

```go
// main.go
package main

import "fmt"

func applyDiscountCopy(total int, off int) {
	total -= off
}

func applyDiscount(total *int, off int) {
	*total -= off
}

func main() {
	bill := 1200
	applyDiscountCopy(bill, 200)
	fmt.Println("After value call:", bill)

	applyDiscount(&bill, 200)
	fmt.Println("After pointer call:", bill)

	tip := new(150)
	fmt.Println("Tip pointer value:", *tip)
}
```

**Result:**

```text
After value call: 1200
After pointer call: 1000
Tip pointer value: 150
```

## Nil pointers panic on dereference

A pointer's zero value is `nil`. Reading or writing `*p` when `p` is `nil` crashes immediately:

```go
// main.go
package main

import "fmt"

func main() {
	var p *int
	fmt.Println(*p)
}
```

**Result:**

```text
panic: runtime error: invalid memory address or nil pointer dereference
```

Always check `if p != nil` before dereferencing an optional pointer parameter.

Go also protects you from dangling-pointer bugs automatically: returning `&localVar` from a function is completely safe because the compiler moves `localVar` to managed memory if needed. And unlike C, Go forbids pointer arithmetic like `p + 1`.

## Common mistakes

- **Dereferencing a `nil` pointer without checking `if p != nil`.** Accessing `*p` on a `nil` pointer triggers an immediate runtime panic.
- **Returning or passing pointers for tiny types unnecessarily.** For a plain `int` or `bool`, returning a new value (`return total - off`) is simpler and often faster than mutating through `*int`.
- **Assuming Go has pointer arithmetic.** Expressions like `p++` fail to compile; use slice indexing instead.

## Recap

- Go passes all function arguments by value (copying the value, or copying the pointer address).
- Use `&v` to get a pointer `*T`, and `*p` to read or modify the pointed-to value.
- Go 1.26+ supports `new(expr)` to allocate a pointer with an initial value in one step.
- Guard optional pointer parameters with `if p != nil` to prevent nil-pointer panics.

**You have finished Chapter 6.** Next, Chapter 7 teaches structs, methods, embedding, and builds Corner Café's order calculator CLI.
