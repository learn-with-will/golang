---
slug: arrays
title: "Fixed-size arrays"
topic: collections
kind: concept
summary: "Understand Go's fixed-size arrays, why size is part of the type, and why assigning an array copies every element."
goal: "Declare fixed-size arrays in Go and explain why array assignment copies values instead of sharing memory."
requires: [switch-statements]
aliases: []
api: ["[N]T", "len(a)"]
tags: [arrays, collections, values, memory]
related: [switch-statements, slices-and-append]
---
## Why you need it

> **Key idea:** A Go **array** has a fixed length built into its type, and assigning or passing it **copies every element**.

Corner Café prints three standard cup sizes on every chalkboard (`Small`, `Medium`, `Large`). That list never grows or shrinks during service.

In Go, fixed-size sequences are called arrays. Knowing how arrays behave explains why Go's resizable lists (taught in the next lesson) work the way they do.

> **Array:** a fixed-length, contiguous sequence of elements of one type whose size `[N]` is part of the type itself.

## Fixed size is part of the type

An `[3]string` and an `[4]string` are **different types** in Go. You cannot assign one to the other or pass `[4]string` where `[3]string` is expected.

Let the compiler count elements for you with `[...]string{"Small", "Medium", "Large"}`, or write the length explicitly:

```go
// main.go
package main

import "fmt"

func main() {
	cups := [3]string{"Small", "Medium", "Large"}
	backup := cups
	backup[0] = "Tiny"

	fmt.Println("cups:", cups)
	fmt.Println("backup:", backup)
	fmt.Println("equal?:", [3]int{1, 2, 3} == [3]int{1, 2, 3})
}
```

**Result:**

```text
cups: [Small Medium Large]
backup: [Tiny Medium Large]
equal?: true
```

## Arrays are values, not pointers

> **You might think:** `backup := cups` makes `backup` point to the same underlying data as `cups`.
>
> **Actually:** `backup := cups` copies all three elements into a brand-new array. Changing `backup[0]` leaves `cups[0]` untouched.

Because arrays copy on assignment and on function calls, large arrays are expensive to pass around directly. Arrays are also comparable with `==` when their element type is comparable.

| Property | Go Array `[3]string` |
|---|---|
| Size | Fixed at compile time (`3` is part of the type) |
| Zero value | `["" "" ""]` (all elements at zero value) |
| Assignment `b := a` | Copies every element |
| Typical everyday use | Fixed buffers, coordinates, backing storage for resizable views |

## Common mistakes

- **Trying to append to an array.** Arrays cannot grow or shrink after declaration. Use a resizable `[]T` sequence (lesson 5.2) whenever item count changes.
- **Assigning `[2]int` to a variable of type `[3]int`.** Different sizes are incompatible types and fail to compile with a type mismatch.
- **Modifying an array inside a helper function and expecting the caller's copy to change.** Passing an array copies it by value.

## Recap

- An array `[N]T` stores `N` elements of type `T` in a single block of memory.
- The length `N` is part of the type; `[2]int` and `[3]int` cannot be mixed.
- Assigning or passing an array copies every element by value.
- Comparable arrays support `==` and `!=`.

**You now understand Go's fixed-size arrays.** Next, lesson 5.2 introduces `[]T`—Go's flexible, resizable everyday sequence.
