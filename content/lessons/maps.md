---
slug: maps
title: "Maps and the comma-ok idiom"
topic: collections
kind: task
summary: "Store key-value pairs in maps, initialize before writing, check missing keys with comma-ok, and expect random order."
goal: "Create, read, update, delete, and range over Go maps safely without hitting nil-map panics."
requires: [slices-and-append]
aliases: []
api: ["map[K]V", "make(map[K]V)", "delete"]
tags: [maps, collections, lookup, comma-ok]
related: [slices-and-append, project-menu-tracker]
---
## Why you need it

> **Key idea:** Maps give fast key-value lookups, return the **zero value** on missing keys, and panic if you write to a **`nil` map**.

At Corner Café, looking up `"Oat Latte"` in a slice requires scanning items one by one. When a menu grows to fifty drinks and modifiers, you want instant lookup by drink name.

Go's `map[K]V` stores unordered key-value pairs with `O(1)` average lookup. Knowing how to distinguish a missing key from a `0` price—and avoiding `nil` map writes—keeps lookups rock solid.

> **Map:** a built-in hash table mapping unique comparable keys of type `K` to values of type `V`.

## Creating, reading, and deleting entries

Create maps with a literal (`map[string]int{...}`) or `make(map[string]int)`. Remove an entry with `delete(m, key)`.

> **You might think:** Reading a missing key from a map crashes or returns an error.
>
> **Actually:** Reading `prices["Matcha"]` returns `0` (the value type's zero value). Use the **comma-ok** form `v, ok := prices[k]` to check whether the key was actually present.

```go
// main.go
package main

import "fmt"

func main() {
	prices := map[string]int{
		"Espresso": 300,
		"Latte":    450,
	}
	prices["Mocha"] = 525

	if p, ok := prices["Matcha"]; ok {
		fmt.Println("Matcha:", p)
	} else {
		fmt.Println("Matcha not on menu (zero value):", p)
	}

	delete(prices, "Latte")
	fmt.Println("Menu count:", len(prices))
}
```

**Result:**

```text
Matcha not on menu (zero value): 0
Menu count: 2
```

## Nil maps panic on write; iteration order is random

Look what happens when you write to an uninitialized (`nil`) map:

```go
// main.go
package main

func main() {
	var prices map[string]int
	prices["Latte"] = 450
}
```

**Result:**

```text
panic: assignment to entry in nil map

goroutine 1 [running]:
main.main()
```

Reading from or calling `len` or `delete` on a `nil` map is harmless, but **writing** panics. Always initialize with `make` or `{}` before inserting keys.

Also, Go **randomizes map iteration order** intentionally on every `for k, v := range m` loop so code never silently depends on hash layout. Sort a slice of keys when you need deterministic output.

## Try it

**Step 1.** Save the working `prices` map snippet above in `main.go` and run `go run .`.

**Step 2.** Add a `for drink, cents := range prices` loop at the end of `main()` and run `go run .` three times to watch the print order vary.

**Step 3.** Change `"Matcha"` to `"Espresso"` in the comma-ok check and confirm `ok` becomes `true`.

## Common mistakes

- **Writing to a `var m map[string]int` without `make` or `{}`.** Inserting into a `nil` map always panics at runtime. Initialize with `m := make(map[string]int)` or `m := map[string]int{}`.
- **Checking `if prices[k] == 0` to test whether a key exists.** A free promotion (`0` cents) looks identical to a missing key. Always use `price, ok := prices[k]`.
- **Relying on map `range` order.** Output order changes between runs; sort keys separately when printing receipts or reports.

## Recap

- Declare maps as `map[K]V` and initialize with `make` or a map literal before writing keys.
- Use `val, ok := m[key]` to tell a missing key apart from a stored zero value.
- Use `delete(m, key)` to remove entries safely (even if the key is missing).
- Never rely on map iteration order; Go randomizes it by design.

**You now know Go's three core collections.** Next, lesson 5.4 combines slices and maps to build Corner Café's menu and stock tracker.
