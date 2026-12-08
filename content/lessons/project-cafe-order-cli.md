---
slug: project-cafe-order-cli
title: "Project: Corner Café order calculator"
topic: structs-and-methods
kind: build
summary: "Build a multi-file Corner Café order calculator using structs, pointer-receiver methods, named returns, and formatted output."
goal: "Combine Track 1 concepts into a two-file Go CLI that builds a customer order, computes totals, and prints an itemized receipt."
requires: [struct-embedding]
aliases: []
tags: [project, structs, methods, cli]
related: [methods-and-receivers, packages-and-exports]
---
## What you'll build

> **Key idea:** Split **domain types and methods** into `order.go` and **receipt formatting** into `main.go` inside one clean `package main` module.

A two-file Go CLI (`order.go` and `main.go`) in a new `ordercli` folder that builds Maya's café order and prints an itemized summary:

```text
Order for Maya
  Espresso     x2  $ 6.00
  Oat Latte    x1  $ 4.75
Subtotal: $10.75 | Tax: $0.86 | Total: $11.61
```

- `LineItem` and `Order` structs model the café order cleanly.
- Pointer-receiver method `(o *Order) Add(...)` appends new items.
- Value-receiver method `(o Order) Totals(taxPercent int)` returns `(subtotal, tax, total int)`.

## Steps

**Step 1. Initialize the module and create `order.go`.** Make a new folder `ordercli`, run `go mod init cornercafe/ordercli`, and create `order.go` in `package main`. Define `LineItem` (`Drink string`, `Qty int`, `PriceCents int`) and `Order` (`Customer string`, `Lines []LineItem`).

**Step 2. Add `Order` methods.** In `order.go`, add `func (o *Order) Add(drink string, qty, priceCents int)` to append a `LineItem` to `o.Lines`. Add `func (o Order) Totals(taxPercent int) (subtotal, tax, total int)` to loop over `o.Lines`, sum `l.Qty * l.PriceCents`, compute rounded tax `(subtotal*taxPercent + 50) / 100`, and return all three cent totals.

**Step 3. Write `printReceipt` and `main` in `main.go`.** Create `main.go` in `package main`. Write `printReceipt(o Order, taxPercent int)` to print the customer heading, each line item, and the formatted `Subtotal`, `Tax`, and `Total`. In `main()`, build `Order{Customer: "Maya"}`, add `2` Espressos (`300`) and `1` Oat Latte (`475`), and call `printReceipt(order, 8)`.

**Step 4. Vet and run both files together.** Run `go vet .` and `go run .` from inside `ordercli` (passing `.` compiles every `.go` file in the directory).

## Check your work

1. Run `go vet .` and verify zero warnings.
2. Run `go run .` and confirm `Subtotal: $10.75 | Tax: $0.86 | Total: $11.61`.
3. Add `order.Add("Mocha", 1, 525)` in `main()` and confirm the printed subtotal becomes `$16.00`, tax `$1.28`, and total `$17.28`.

## Solution

```go
// order.go
package main

type LineItem struct {
	Drink      string
	Qty        int
	PriceCents int
}

type Order struct {
	Customer string
	Lines    []LineItem
}

func (o *Order) Add(drink string, qty, priceCents int) {
	o.Lines = append(o.Lines, LineItem{Drink: drink, Qty: qty, PriceCents: priceCents})
}

func (o Order) Totals(taxPercent int) (subtotal, tax, total int) {
	for _, l := range o.Lines {
		subtotal += l.Qty * l.PriceCents
	}
	tax = (subtotal*taxPercent + 50) / 100
	return subtotal, tax, subtotal + tax
}
```

```go
// main.go
package main

import "fmt"

func printReceipt(o Order, taxPercent int) {
	fmt.Printf("Order for %s\n", o.Customer)
	for _, l := range o.Lines {
		line := l.Qty * l.PriceCents
		fmt.Printf("  %-12s x%d  $%2d.%02d\n", l.Drink, l.Qty, line/100, line%100)
	}
	sub, tax, total := o.Totals(taxPercent)
	fmt.Printf("Subtotal: $%d.%02d | Tax: $%d.%02d | Total: $%d.%02d\n",
		sub/100, sub%100, tax/100, tax%100, total/100, total%100)
}

func main() {
	order := Order{Customer: "Maya"}
	order.Add("Espresso", 2, 300)
	order.Add("Oat Latte", 1, 475)
	printReceipt(order, 8)
}
```

## Recap

- Splitting `order.go` and `main.go` within `package main` keeps business types separate from terminal output.
- Pointer receivers (`*Order`) let `Add` grow `o.Lines` on the caller's struct.
- Named return values `(subtotal, tax, total int)` clarify same-type return pairs.
- Running `go run .` builds all `.go` files in the package together automatically.

**You have finished Track 1 (Foundations).** Next, Track 2 opens with Chapter 8 on packages, modules, and real Go project layout.
