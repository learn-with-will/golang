---
slug: project-receipt-formatter
title: "Project: the café receipt formatter"
topic: strings-and-formatting
kind: build
summary: "Build a Corner Café receipt program using exact integer cents, string helpers, and aligned fmt.Printf columns."
goal: "Write a standalone Go program that computes exact cent totals and prints a neatly aligned 30-column café receipt."
requires: [formatting-with-fmt]
aliases: []
tags: [project, fmt, strings, cents]
related: [numbers-and-conversions, formatting-with-fmt]
---
## What you'll build

> **Key idea:** Combine **exact integer cents** with **`fmt.Printf` alignment** to print a clean receipt.

A standalone program `main.go` in a new `receipt` folder that prints a 30-character-wide itemized receipt:

```text
==============================
         CORNER CAFE
==============================
Espresso       x2   $   6.00
Oat Latte      x1   $   4.75
Mocha          x1   $   5.25
------------------------------
Subtotal            $  16.00
Tax (8%)            $   1.28
TOTAL               $  17.28
==============================
```

- Every price, subtotal, tax, and total stays in integer cents—zero float rounding drift.
- Dividers span 30 characters using `strings.Repeat`.
- Drink names align cleanly on the left; dollar amounts align cleanly on the right.

## Steps

**Step 1. Initialize the module and define the prices.** Create a folder `receipt`, run `go mod init cornercafe/receipt`, and create `main.go`. Set `const taxPercent = 8` and define three items in cents:
- Espresso: quantity `2`, price `300`
- Oat Latte: quantity `1`, price `475`
- Mocha: quantity `1`, price `525`

**Step 2. Compute line totals, subtotal, tax, and grand total.** Multiply quantity by unit price for each line, add them into `subtotal`, compute rounded integer tax as `(subtotal*taxPercent + 50) / 100`, and add `subtotal + tax` into `total`.

**Step 3. Build dividers and print the header.** Create `bar := strings.Repeat("=", 30)` and `dash := strings.Repeat("-", 30)`. Print `bar`, center `"CORNER CAFE"` across 30 columns with `%20s\n`, and print `bar` again.

**Step 4. Print itemized lines and totals.** Format each line with `%-14s x%d   $%4d.%02d\n` using `line/100` for dollars and `line%100` for cents. Print `dash`, then print `Subtotal`, `Tax (8%)`, and `TOTAL` with `%-19s $%4d.%02d\n`, ending with `bar`.

## Check your work

1. Run `go vet .` and `go run .` in your `receipt` folder.
2. Confirm `Subtotal` is `$  16.00`, `Tax (8%)` is `$   1.28`, and `TOTAL` is `$  17.28`.
3. Change Espresso's quantity to `3` and re-run: confirm `Subtotal` becomes `$  19.00`, `Tax (8%)` becomes `$   1.52`, and `TOTAL` becomes `$  20.52`.
4. Verify that every dollar column lines up vertically on the decimal point.

## Solution

```go
// main.go
package main

import (
	"fmt"
	"strings"
)

func main() {
	const taxPercent = 8
	l1, l2, l3 := 2*300, 1*475, 1*525
	subtotal := l1 + l2 + l3
	tax := (subtotal*taxPercent + 50) / 100
	total := subtotal + tax
	bar, dash := strings.Repeat("=", 30), strings.Repeat("-", 30)

	fmt.Printf("%s\n%20s\n%s\n", bar, "CORNER CAFE", bar)
	fmt.Printf("%-14s x%d   $%4d.%02d\n", "Espresso", 2, l1/100, l1%100)
	fmt.Printf("%-14s x%d   $%4d.%02d\n", "Oat Latte", 1, l2/100, l2%100)
	fmt.Printf("%-14s x%d   $%4d.%02d\n", "Mocha", 1, l3/100, l3%100)
	fmt.Printf("%s\n%-19s $%4d.%02d\n", dash, "Subtotal", subtotal/100, subtotal%100)
	fmt.Printf("%-19s $%4d.%02d\n", "Tax (8%)", tax/100, tax%100)
	fmt.Printf("%-19s $%4d.%02d\n%s\n", "TOTAL", total/100, total%100, bar)
}
```

Repeating three separate lines (`l1`, `l2`, `l3`) works for three drinks, but breaks down for twenty items. Chapters 4 and 5 introduce loops and dynamic collections so one loop prints any order size.

## Recap

- Integer cents (`300` for `$3.00`) keep financial math exact without floating-point drift.
- `(subtotal*taxPercent + 50) / 100` rounds integer cents cleanly to the nearest penny.
- Combining `strings.Repeat`, `%-Ns`, `%Nd`, and `%02d` builds crisp terminal receipts.

**You have finished Chapter 3.** Next, Chapter 4 teaches `if`, `for`, and `switch` so your café programs can make decisions and repeat work.
