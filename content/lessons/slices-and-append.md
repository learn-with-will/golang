---
slug: slices-and-append
title: "Slices, capacity and append"
topic: collections
kind: task
summary: "Work with dynamic slices, understand the {pointer, len, cap} header, assign append results, and copy safely."
goal: "Create, append to, sub-slice, and copy Go slices without triggering backing-array aliasing bugs."
requires: [arrays]
aliases: []
api: ["[]T", "append", "make / copy"]
tags: [slices, append, capacity, collections]
related: [arrays, maps]
---
## Why you need it

> **Key idea:** A **slice** is a three-field header over an underlying array, so you must always keep **`s = append(s, x)`** and copy before mutating shared windows.

An order at Corner Café might hold one drink or twelve. Fixed arrays cannot grow when a customer adds an extra pastry at the register.

Slices solve this. Nearly every list in Go code is a slice, so knowing how length, capacity, and `append` interact prevents subtle overwrite bugs.

> **Slice:** a lightweight descriptor `{pointer, length, capacity}` that views a contiguous section of a backing array.

## The slice header and `append`

Step through what happens as a slice grows past its backing array:

```flow
@steps
nilslice: var order []string | len=0, cap=0 @primary
hdr: Slice header | ptr, len=2, cap=2 @blue
full: append(..., "Mocha") | cap full -> allocates bigger array @amber
rebind: order = append(...) | points to new array @green
nilslice -> hdr: append 2 items
= Appending to a nil slice allocates a backing array and returns a new header.
hdr -> full: append 3rd item
= When len equals cap, append allocates a larger backing array and copies items over.
full -> rebind: assign return value
= Assigning back to order updates your header so you never read stale length or pointer data.
```

> **You might think:** Calling `append(order, "Mocha")` modifies `order` in place even if you ignore its return value.
>
> **Actually:** `append` returns a **new** slice header. When the backing array reallocates, ignoring the return value leaves your variable pointing at the old header.

## Sub-slicing shares memory

Taking a window like `menu[:2]` does **not** copy items—it shares the same backing array:

```go
// main.go
package main

import "fmt"

func main() {
	var order []string
	fmt.Printf("nil? %t len=%d cap=%d\n", order == nil, len(order), cap(order))

	order = append(order, "Espresso", "Latte")
	fmt.Printf("after append: %v len=%d cap=%d\n", order, len(order), cap(order))

	menu := []string{"Espresso", "Latte", "Mocha", "Tea"}
	morning := menu[:2]
	morning[1] = "Oat Latte"
	fmt.Println("menu:", menu)
	fmt.Println("morning:", morning)

	safe := make([]string, len(menu))
	copy(safe, menu)
	safe[0] = "Matcha"
	fmt.Println("safe:", safe, "| menu still:", menu)
}
```

**Result:**

```text
nil? true len=0 cap=0
after append: [Espresso Latte] len=2 cap=2
menu: [Espresso Oat Latte Mocha Tea]
morning: [Espresso Oat Latte]
safe: [Matcha Oat Latte Mocha Tea] | menu still: [Espresso Oat Latte Mocha Tea]
```

Notice two handy facts:
1. A `nil` slice (`var order []string`) is ready for `append` immediately—no `make` needed unless you want to pre-allocate capacity (`make([]string, 0, 10)`).
2. `copy(dst, src)` copies up to `min(len(dst), len(src))` items into an independent slice so changes never leak back.

## Try it

**Step 1.** Save the snippet above in `main.go` and run `go run .`.

**Step 2.** Add `morning = append(morning, "Chai")` right after `morning[1] = "Oat Latte"` and watch `menu[2]` change from `"Mocha"` to `"Chai"` because `morning` had spare capacity!

**Step 3.** Replace `morning := menu[:2]` with `menu[:2:2]` (a full-slice expression capping capacity at `2`) and re-run to confirm `menu` stays protected.

## Common mistakes

- **Ignoring the return value of `append`.** Always write `s = append(s, x)`; a bare `append(s, x)` fails `go vet` and discards grown slices.
- **Mutating or appending to a sub-slice without capping capacity.** Because `menu[:2]` inherits `menu`'s extra capacity, appending to `morning` can overwrite `menu[2]`. Use `copy` or `menu[:2:2]` when sharing windows.
- **Calling `copy` into an empty slice (`var dst []string`).** `copy` copies `min(len(dst), len(src))` elements, so `len(dst) == 0` copies zero items. Allocate `dst` with `make([]string, len(src))`.

## Recap

- A slice wraps a pointer, length (`len`), and capacity (`cap`) over a backing array.
- A `nil` slice has length and capacity `0` and works cleanly with `append`.
- Always assign `s = append(s, item)` so length updates and reallocations are kept.
- Sub-slices share backing arrays; use `copy` or full-slice expressions `s[low:high:max]` to isolate edits.

**You can now grow, window, and copy slices safely.** Next, lesson 5.3 covers key-value lookups with `map[K]V`.
