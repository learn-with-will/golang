---
slug: slices-maps-and-iter
title: "Standard slices, maps and iter"
topic: generics-and-iterators
kind: task
summary: "Replace boilerplate loops with standard slices and maps helpers (Go 1.21+) and write lazy range iterators with iter."
goal: "Sort, search, and clone with the standard slices and maps packages and write range-over-func iterators using iter.Seq2."
requires: [generic-types-and-constraints]
aliases: []
api: ["slices.Sort", "maps.Keys", "iter.Seq"]
tags: [slices, maps, iter, generics, stdlib]
related: [generic-types-and-constraints, unit-and-table-tests]
---
## Why you need it

> **Key idea:** Reach for the standard **`slices`** and **`maps`** packages instead of hand-writing sort or clone helpers, and use **`iter`** (Go 1.23+) to stream sequences lazily with `for range`.

Corner Café often sorts menus, checks whether a drink appears in a slice, or streams matching menu items in alphabetical order without building extra intermediate slices.

The generic `slices` and `maps` packages (Go 1.21+) plus `iter` (Go 1.23+) replace dozens of lines of repetitive loops cleanly.

> **Iterator function:** a function matching `iter.Seq[V]` or `iter.Seq2[K, V]` that pushes items to a `yield` callback so callers can loop over it with `for range`.

## Everyday helpers in `slices` and `maps`

| Package & helper | Purpose |
|---|---|
| `slices.Contains(s, v)` | Checks if `v` appears in slice `s` |
| `slices.Sort(s)` | Sorts an ordered slice in place |
| `slices.Sorted(seq)` | Collects an `iter.Seq` into a newly sorted slice (Go 1.23+) |
| `slices.Clone(s)` | Returns a shallow copy of slice `s` |
| `maps.Keys(m)` / `maps.Values(m)` | Returns lazy `iter.Seq` iterators over a map (Go 1.23+) |
| `maps.Clone(m)` | Returns a shallow copy of map `m` |

## Streaming sorted menu items with `iter`

Notice how `slices.Sorted(maps.Keys(prices))` sorts map keys cleanly in one line, and `FilterByMin` returns a lazy `iter.Seq2[string, int]`:

```go
// main.go
package main

import (
	"fmt"
	"iter"
	"maps"
	"slices"
)
func FilterByMin(prices map[string]int, minCents int) iter.Seq2[string, int] {
	return func(yield func(string, int) bool) {
		for _, k := range slices.Sorted(maps.Keys(prices)) {
			if prices[k] >= minCents && !yield(k, prices[k]) {
				return
			}
		}
	}
}
func main() {
	menu := map[string]int{"Espresso": 300, "Latte": 450, "Mocha": 525}
	for drink, cents := range FilterByMin(menu, 400) {
		fmt.Printf("%s: $%d.%02d\n", drink, cents/100, cents%100)
	}
}
```

**Result:**

```text
Latte: $4.50
Mocha: $5.25
```

> **You might think:** Custom `iter.Seq` iterators ignore `break` inside a caller's `for range` loop.
>
> **Actually:** When the caller executes `break` or `return`, `yield(...)` returns `false`. Checking `if !yield(...) { return }` stops the iterator cleanly right away.

## Try it

**Step 1.** Save the `FilterByMin` snippet in `main.go` and run `go vet .` and `go run .`.

**Step 2.** Add an early `break` inside the `for drink, cents := range FilterByMin(...)` loop after printing the first item, and add a `fmt.Println("stopping")` right before `return` inside `FilterByMin` to watch early exit work.

**Step 3.** Use `slices.Contains` on `[]string{"Espresso", "Latte", "Mocha"}` to check for `"Mocha"`.

## Common mistakes

- **Ignoring the `bool` returned by `yield(...)` inside an iterator.** Continuing to call `yield` after it returns `false` triggers a runtime panic (`range function continued iteration after function for loop body returned false`). Always check `if !yield(...) { return }`.
- **Reaching for old `sort.Slice` when `slices.Sort` or `slices.SortFunc` is cleaner and faster.** Generic `slices` helpers avoid reflection and `any` boxing.
- **Forgetting that `slices.Sort` sorts in place.** Use `slices.Sorted` or `slices.Clone` first if you need to keep the original slice order unchanged.

## Recap

- Use standard `slices` (`Contains`, `Sort`, `Sorted`, `Clone`) and `maps` (`Keys`, `Values`, `Clone`) instead of writing custom loops.
- `iter.Seq[V]` and `iter.Seq2[K, V]` (Go 1.23+) let custom functions stream values directly in `for range` loops.
- Always stop iterating immediately (`return`) when `yield` returns `false`.

**You have finished Chapter 12.** Next, Chapter 13 covers Go's built-in `testing` package, table-driven subtests, in-memory fakes, speed measurements, and fuzzing.
