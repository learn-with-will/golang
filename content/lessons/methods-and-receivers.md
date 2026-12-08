---
slug: methods-and-receivers
title: "Methods and value vs pointer receivers"
topic: structs-and-methods
kind: task
summary: "Attach methods to Go structs, choose between value and pointer receivers, and mutate state reliably."
goal: "Write struct methods with value receivers for reading and pointer receivers for mutation."
requires: [defining-structs]
aliases: []
api: ["func (t T)", "func (t *T)"]
tags: [structs, methods, receivers, pointers]
related: [defining-structs, struct-embedding]
---
## Why you need it

> **Key idea:** A **method** is a function with a **receiver** parameter—use a **pointer receiver** `*T` when the method modifies the struct, and a **value receiver** `T` when it only reads.

Corner Café's `Order` struct holds a customer name, a list of items, and a running total. Instead of passing orders into free functions everywhere, you can attach `order.AddItem(...)` and `order.Summary()` directly to `Order`.

Choosing the right receiver type keeps your updates working and your code predictable.

> **Method:** a function attached to a specific type via a receiver parameter placed between `func` and the method name.

> **Receiver:** the target value (`(o Order)` or `(o *Order)`) on which a method is called.

## Value receivers versus pointer receivers

| Receiver style | Signature | Effect on caller's struct | When to choose it |
|---|---|---|---|
| Value receiver | `func (o Order) Summary() string` | Operates on a copy | Read-only methods and tiny immutable types |
| Pointer receiver | `func (o *Order) AddItem(...)` | Modifies the caller's struct | Mutating methods or large structs |

```go
// main.go
package main

import "fmt"
type Order struct {
	Customer string
	Items    []string
	Total    int
}
func (o Order) Summary() string {
	return fmt.Sprintf("%s: %d item(s), $%d.%02d",
		o.Customer, len(o.Items), o.Total/100, o.Total%100)
}
func (o *Order) AddItem(drink string, cents int) {
	o.Items = append(o.Items, drink)
	o.Total += cents
}
func main() {
	order := Order{Customer: "Maya"}
	order.AddItem("Espresso", 300)
	order.AddItem("Oat Latte", 475)
	fmt.Println(order.Summary())
}
```

**Result:**

```text
Maya: 2 item(s), $7.75
```

> **You might think:** Calling `order.AddItem(...)` requires writing `(&order).AddItem(...)` because `AddItem` takes `*Order`.
>
> **Actually:** Whenever `order` is an addressable variable, Go automatically takes `&order` for pointer-receiver methods, and dereferences pointers for value-receiver methods.

If any method on a struct needs a pointer receiver, give **all** methods on that struct pointer receivers in larger codebases for consistency.

## Try it

**Step 1.** Save the `Order` program above into `main.go` and run `go vet .` and `go run .`.

**Step 2.** Temporarily change `(o *Order) AddItem` to `(o Order) AddItem` (a value receiver) and re-run to watch the total stay `$0.00` because edits happen on a copy!

**Step 3.** Restore `(o *Order) AddItem` and add a `(o *Order) ApplyDiscount(cents int)` method that subtracts from `o.Total` if `cents <= o.Total`.

## Common mistakes

- **Using a value receiver for a method that updates struct fields.** Changes to `o.Total` inside `func (o Order)` vanish as soon as the method returns. Use `(o *Order)` whenever state changes.
- **Forgetting to guard against a `nil` pointer receiver when dereferencing.** If callers might pass a `nil` `*Order`, check `if o == nil` before reading fields like `o.Customer`.
- **Using `this` or `self` as receiver names.** Idiomatic Go uses short one- or two-letter receiver names matching the type (`o` for `Order`, `d` for `Drink`).

## Recap

- Attach methods to types with `func (recv Type) Name(...)`.
- Use a pointer receiver `(o *Order)` when a method mutates fields or avoids copying large structs.
- Go automatically converts between `order` and `&order` on addressable variables when calling methods.
- Keep receiver names short and consistent across all methods of a type.

**You can now write methods on Go structs.** Next, lesson 7.3 shows how Go favors building bigger structs out of smaller ones instead of class inheritance.
