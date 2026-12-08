---
slug: struct-embedding
title: "Struct embedding and composition"
topic: structs-and-methods
kind: concept
summary: "Compose larger Go structs by embedding smaller ones, understand promoted fields and methods, and avoid inheritance myths."
goal: "Embed structs to share fields and methods in Go while recognizing that embedding is composition, not inheritance."
requires: [methods-and-receivers]
aliases: []
api: ["struct { Embedded }"]
tags: [structs, embedding, composition, oop]
related: [methods-and-receivers, project-cafe-order-cli]
---
## Why you need it

> **Key idea:** Go has **no class inheritance**; instead, you **embed** one struct inside another to compose fields and methods cleanly.

Both drink orders and supplier invoices at Corner Café need audit metadata (`CreatedBy` and a `Stamp()` helper). Copying those fields and helpers into every struct duplicates code.

Go lets you embed an `Audit` struct directly inside `Order` without naming a field for it, promoting `Audit`'s fields and methods onto `Order`.

> **Composition:** building complex types by combining smaller independent structs rather than inheriting from a parent class.

> **Struct embedding:** placing a struct type name inside another struct without a field name so its fields and methods are promoted to the outer type.

## Embedding and promoted methods

```go
// main.go
package main

import "fmt"
type Audit struct {
	CreatedBy string
}
func (a Audit) Stamp() string {
	return "recorded by " + a.CreatedBy
}
type Order struct {
	Audit
	Customer string
	Total    int
}
func main() {
	order := Order{
		Audit:    Audit{CreatedBy: "barista-1"},
		Customer: "Leo",
		Total:    525,
	}
	fmt.Println(order.Customer, "->", order.Stamp())
	fmt.Println("CreatedBy promoted:", order.CreatedBy)
}
```

**Result:**

```text
Leo -> recorded by barista-1
CreatedBy promoted: barista-1
```

Notice how `order.Stamp()` and `order.CreatedBy` work directly on `order`, while `order.Audit.CreatedBy` also stays available if you need the embedded struct itself.

## Composition is not inheritance

> **You might think:** Because `Order` embeds `Audit`, an `Order` "is-an" `Audit` and can be passed to `func PrintStamp(a Audit)`.
>
> **Actually:** `Order` and `Audit` remain **two distinct types**. You must pass `order.Audit` to a function expecting `Audit`; Go calls `Audit`'s `Stamp()` with `order.Audit` as its receiver, not `order`.

| Aspect | Inheritance (Java / Python) | Struct embedding (Go) |
|---|---|---|
| Type relationship | Subclass **is-a** base class | Outer struct **has-a** embedded struct |
| Receiver inside promoted method | `this` / `self` is the subclass | Receiver is the inner embedded struct (`Audit`) |
| Overriding behavior | Virtual dispatch on subclass | Outer method shadows inner method; no virtual dispatch |

## Common mistakes

- **Passing an outer struct `order` where `Audit` is required.** `PrintStamp(order)` fails to compile; pass `order.Audit`.
- **Expecting an embedded method to see outer struct fields.** `Audit.Stamp()` only sees `Audit` fields, never `Order.Customer`.
- **Embedding two structs that define the same field or method name without disambiguating.** Accessing an ambiguous promoted name fails to compile until you qualify it (`order.Audit.Name`) or define a method on `Order` itself.

## Recap

- Go models reuse through composition instead of class inheritance.
- Embedding `Audit` inside `Order` promotes `Audit`'s fields and methods to `order`.
- Promoted methods still run with the inner embedded struct (`order.Audit`) as their receiver.
- Outer methods or fields with the same name shadow inner ones cleanly.

**You now know how Go composes types with struct embedding.** Next, lesson 7.4 finishes Track 1 with the Corner Café order calculator CLI.
