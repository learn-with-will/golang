---
slug: project-menu-tracker
title: "Project: the menu and stock tracker"
topic: collections
kind: build
summary: "Build a Corner Café order tracker that checks prices and stock in maps, fulfills orders, and records filled items."
goal: "Combine slices, maps, comma-ok checks, and loops to process a multi-item café order with live stock updates."
requires: [maps]
aliases: []
tags: [project, slices, maps, collections]
related: [slices-and-append, maps]
---
## What you'll build

> **Key idea:** Store menu prices and stock counts in **maps**, walk the customer's **slice** order, and update inventory only for valid, in-stock items.

A standalone Go program `main.go` in a `tracker` folder that processes a multi-drink order against Corner Café's menu and stock:

```text
Skipped Mocha (out of stock)
Filled 3 item(s): [Espresso Latte Latte]
Subtotal: $12.00
```

- Menu prices (`int` cents) live in `menu := map[string]int{...}`.
- Available cups live in `stock := map[string]int{...}`.
- Customer drinks arrive in `order := []string{...}`.
- Missing or out-of-stock drinks print a warning and are skipped without charging.

## Steps

**Step 1. Initialize the module and café data.** Create a `tracker` folder, run `go mod init cornercafe/tracker`, and create `main.go`. Populate `menu` (`"Espresso": 300`, `"Latte": 450`, `"Mocha": 525`), `stock` (`"Espresso": 4`, `"Latte": 2`, `"Mocha": 0`), and `order := []string{"Espresso", "Latte", "Mocha", "Latte"}`.

**Step 2. Track totals and fulfilled items.** Declare `subtotal := 0` and `var filled []string`. Loop over `order` with `for _, drink := range order`.

**Step 3. Guard with comma-ok and stock checks.** Inside the loop, look up `price, onMenu := menu[drink]`. If `!onMenu || stock[drink] == 0`, print a skipped message and `continue` to the next item.

**Step 4. Deduct stock and print the summary.** Decrement `stock[drink]--`, add `subtotal += price`, and append `filled = append(filled, drink)`. After the loop, print the count and `filled` slice, then the formatted `Subtotal`.

## Check your work

1. Run `go vet .` and `go run .`.
2. Confirm `Mocha` is skipped, `Filled 3 item(s): [Espresso Latte Latte]` prints, and `Subtotal: $12.00`.
3. Add another `"Latte"` to `order` (making three Lattes when stock starts at `2`). Re-run and verify the third Latte is skipped cleanly instead of dropping stock to `-1`.

## Solution

```go
// main.go
package main

import "fmt"

func main() {
	menu := map[string]int{"Espresso": 300, "Latte": 450, "Mocha": 525}
	stock := map[string]int{"Espresso": 4, "Latte": 2, "Mocha": 0}
	order := []string{"Espresso", "Latte", "Mocha", "Latte"}

	subtotal := 0
	var filled []string
	for _, drink := range order {
		price, onMenu := menu[drink]
		if !onMenu || stock[drink] == 0 {
			fmt.Printf("Skipped %s (out of stock)\n", drink)
			continue
		}
		stock[drink]--
		subtotal += price
		filled = append(filled, drink)
	}
	fmt.Printf("Filled %d item(s): %v\n", len(filled), filled)
	fmt.Printf("Subtotal: $%d.%02d\n", subtotal/100, subtotal%100)
}
```

Putting all logic inside `main()` works for one script, but real tools split pricing, validation, and printing into reusable functions. Chapter 6 teaches functions, multiple returns, `defer`, and pointers.

## Recap

- Maps pair drink names cleanly with prices and remaining stock counts.
- Checking `price, onMenu := menu[drink]` and `stock[drink] == 0` prevents charging for missing or sold-out items.
- Appending fulfilled items to `var filled []string` lets orders grow to any length.

**You have finished Chapter 5.** Next, Chapter 6 introduces functions, multiple return values, `defer`, and pointers.
