---
slug: interfaces
title: "Implicit interfaces and composition"
topic: interfaces
kind: concept
summary: "Define small Go interfaces satisfied implicitly without implements keywords, and compose behavior cleanly."
goal: "Design small implicit Go interfaces and follow the rule of accepting interfaces while returning concrete structs."
requires: [project-layout]
aliases: []
api: ["type I interface", "io.Reader / io.Writer"]
tags: [interfaces, composition, polymorphism, design]
related: [project-layout, interface-values-and-nil]
---
## Why you need it

> **Key idea:** A Go **interface** lists method signatures, and any type that defines those methods satisfies it **automatically**.

Corner Café prints bills for individual drinks (`Drink`) and bundled meal combos (`Combo`). You want one `printBill` helper that works on both—without forcing `Drink` and `Combo` to share a base class or declare an `implements` clause.

Go's implicit interfaces decouple callers from concrete implementations and make testing effortless later.

> **Interface:** a type that specifies a set of method signatures; any type implementing all of those methods satisfies the interface automatically.

## Implicit satisfaction in action

Both `Drink` and `Combo` define `TotalCents() int`, so both satisfy `Pricer` without mentioning `Pricer` anywhere on their struct definitions:

```go
// main.go
package main

import "fmt"

type Pricer interface {
	TotalCents() int
}

type Drink struct {
	Name       string
	PriceCents int
}

func (d Drink) TotalCents() int { return d.PriceCents }

type Combo struct{ Items []Drink }

func (c Combo) TotalCents() int {
	sum := 0
	for _, d := range c.Items {
		sum += d.PriceCents
	}
	return sum - 50
}
```

```go
// main.go (continued)
func printBill(label string, p Pricer) {
	fmt.Printf("%s: $%d.%02d\n", label, p.TotalCents()/100, p.TotalCents()%100)
}

func main() {
	latte := Drink{Name: "Oat Latte", PriceCents: 475}
	combo := Combo{Items: []Drink{latte, {Name: "Cookie", PriceCents: 250}}}
	printBill("Single", latte)
	printBill("Combo", combo)
}
```

**Result:**

```text
Single: $4.75
Combo: $6.75
```

Because satisfaction is implicit, you can define `Pricer` in the caller's package even if `Drink` comes from a third-party package you cannot edit.

## Keep interfaces small and compose them

> **You might think:** Good interfaces list every possible method a struct has (`Get`, `Set`, `Save`, `Print`, `Delete`).
>
> **Actually:** The bigger the interface, the weaker the abstraction. Standard Go interfaces often have **one or two methods** (like `io.Reader`, `fmt.Stringer`, or `error`), and you compose larger ones by embedding small interfaces.

Follow the classic Go design proverb: **"Accept interfaces, return structs."** Accepting a small `Pricer` keeps callers flexible, while returning a concrete `*Order` lets callers access all fields and methods directly.

## Common mistakes

- **Defining huge 8-method interfaces upfront.** Large interfaces couple callers to implementation details and make test doubles painful to write. Start with 1–2 methods needed at the call site.
- **Returning interfaces from constructors (`func NewOrder() OrderAPI`) unnecessarily.** Returning concrete `*Order` already satisfies any interface callers choose to define later.
- **Putting interfaces in the same package as the implementation before a second implementation exists.** Let consumers define small interfaces for what *they* need.

## Recap

- Interfaces define behavior through method signatures; types satisfy them implicitly with no `implements` keyword.
- Small 1–2 method interfaces compose cleanly by embedding other interfaces.
- Prefer accepting small interfaces in parameters and returning concrete types from constructors.
- Consumer-defined interfaces keep packages decoupled and easy to test.

**You now know how Go defines and satisfies interfaces.** Next, lesson 9.2 explains what an interface value actually holds in memory—and why the typed-nil trap catches so many Go developers.
