---
slug: defining-structs
title: "Defining and initializing structs"
topic: structs-and-methods
kind: concept
summary: "Group related café data into custom struct types, initialize fields cleanly by name, and rely on zero values."
goal: "Define Go struct types, initialize them with named field literals, and explain struct copy semantics."
requires: [pointers]
aliases: []
api: ["type T struct", "%+v"]
tags: [structs, types, data-modeling, basics]
related: [pointers, methods-and-receivers]
---
## Why you need it

> **Key idea:** A **struct** bundles related fields—like a drink's name, price, and decaf flag—into one named Go type.

In earlier chapters, Corner Café tracked parallel maps (`menu` and `stock`) for the same drinks. Keeping three separate variables or maps synchronized by hand invites bugs as orders grow.

Go uses structs to group fields that belong together under a single type name.

> **Struct:** a composite data type that groups named fields of possibly different types into one record.

## Defining and creating structs

Declare a struct type with `type Name struct { ... }`. Always prefer **keyed field literals** (`Name: "Oat Latte"`) so adding a new field later never breaks existing initializers.

```go
// main.go
package main

import "fmt"

type Drink struct {
	Name       string
	PriceCents int
	Decaf      bool
}

func main() {
	var empty Drink
	latte := Drink{
		Name:       "Oat Latte",
		PriceCents: 475,
	}
	fmt.Printf("Empty: %+v\n", empty)
	fmt.Printf("Latte: %+v\n", latte)
}
```

**Result:**

```text
Empty: {Name: PriceCents:0 Decaf:false}
Latte: {Name:Oat Latte PriceCents:475 Decaf:false}
```

Notice two handy details:
- Any omitted field (`Decaf` on `latte`) starts at its zero value (`false`).
- Printing with `%+v` includes each field's name alongside its value.

## Structs are values, and Go 1.27 field selectors

> **You might think:** Assigning `b := a` where `a` is a `Drink` shares the same struct in memory.
>
> **Actually:** Assigning a struct copies all of its fields into a separate record. Pass a pointer (`&latte`) when a helper needs to modify the original struct.

Two structs of the same type compare equal with `==` when every field type is comparable. Also, in **Go 1.27+**, struct literals can even initialize fields from embedded structs directly using selector keys.

## Common mistakes

- **Using positional struct literals (`Drink{"Latte", 475, false}`).** Positional literals break or silently swap values if anyone reorders or adds fields later. Always name every field (`Name: "Latte"`).
- **Forgetting that copying a struct copies any slice header inside it.** While top-level fields copy independently, an embedded slice header still shares its backing array unless copied explicitly.
- **Comparing structs that contain slices or maps with `==`.** Because slices and maps are not comparable, a struct containing them cannot be compared with `==`.

## Recap

- Define custom records with `type Name struct { ... }`.
- Initialize structs with named fields; omitted fields start at their safe zero values.
- Structs are copied by value on assignment and function calls; pass `&s` to share or mutate.
- Use `%+v` to print struct field names and values when debugging.

**You can now model café records with structs.** Next, lesson 7.2 attaches functions directly onto struct types.
