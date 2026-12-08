---
slug: json-and-csv
title: "JSON and CSV data"
topic: files-and-data
kind: task
summary: "Marshal and unmarshal structs with encoding/json struct tags (including omitzero), and parse rows with encoding/csv."
goal: "Encode and decode JSON structs using struct tags and read or write CSV records cleanly using the standard library."
requires: [files-and-paths]
aliases: []
api: ["json.Marshal", "json.Unmarshal", "csv.NewReader"]
tags: [json, csv, encoding, struct-tags]
related: [files-and-paths, time-and-durations]
---
## Why you need it

> **Key idea:** **`encoding/json`** maps **exported** struct fields using `` `json:"..."` `` tags, and **`encoding/csv`** streams comma-separated rows cleanly.

Corner Café exports menu catalogs in CSV for spreadsheets and exchanges order payloads with web clients in JSON.

Knowing which struct fields serialize—and how modern Go handles empty vs zero values and JSON v2—prevents missing fields in API payloads.

> **Struct tag:** a raw backtick string attached after a struct field (`json:"id"`) that packages like `encoding/json` inspect to map field names and options.

## JSON marshaling, `omitempty`, and `omitzero`

Only **exported** (uppercase) struct fields are encoded or decoded by `encoding/json`; lowercase fields are silently skipped. Add `` `json:"..."` `` tags to control key names and omission rules:

| Tag option | Behavior | Best use |
|---|---|---|
| `json:"drink"` | Uses lowercase `"drink"` key | Standard JSON naming |
| `json:"note,omitempty"` | Skips empty strings, `0`, `false`, nil pointers, empty slices/maps | Legacy empty checks |
| `json:"note,omitzero"` | Skips any zero value, or calls `IsZero() bool` (Go 1.24+) | Structs like `time.Time` and clean zero omission |
| `json:"-"` | Always omits field from JSON | Secrets or internal fields |

In **Go 1.27**, `encoding/json/v2` provides a newer, stricter implementation alongside `encoding/json` (now formally v1, powered by v2 under compatibility options).

```go
// main.go
package main

import (
	"encoding/csv"
	"encoding/json"
	"fmt"
	"strings"
)
type Order struct {
	ID    string `json:"id"`
	Drink string `json:"drink"`
	Note  string `json:"note,omitzero"`
}
func main() {
	o := Order{ID: "ORD-1", Drink: "Oat Latte"}
	b, _ := json.Marshal(o)
	fmt.Println("JSON:", string(b))
	var decoded Order
	_ = json.Unmarshal(b, &decoded)
	fmt.Printf("Decoded: %+v\n", decoded)
	r := csv.NewReader(strings.NewReader("drink,cents\nEspresso,300\n"))
	rows, _ := r.ReadAll()
	fmt.Println("CSV row 1:", rows[1])
}
```

**Result:**

```text
JSON: {"id":"ORD-1","drink":"Oat Latte"}
Decoded: {ID:ORD-1 Drink:Oat Latte Note:}
CSV row 1: [Espresso 300]
```

> **You might think:** `json.Unmarshal(b, decoded)` fills `decoded` directly.
>
> **Actually:** `json.Unmarshal` needs a **pointer** (`&decoded`) so it can write into your variable. Passing a non-pointer returns an `InvalidUnmarshalError`.

## Try it

**Step 1.** Save the `jsoncsv` example in `main.go` and run `go vet .` and `go run .`.

**Step 2.** Set `Note: "extra hot"` on `Order` and verify `"note":"extra hot"` appears in the JSON output.

**Step 3.** Add an unexported field `secret int` to `Order`, marshal again, and confirm `encoding/json` ignores unexported fields.

## Common mistakes

- **Leaving struct fields lowercase when encoding JSON.** Unexported fields like `drink string` produce `{}` because `encoding/json` cannot access them. Capitalize fields and add `` `json:"drink"` `` tags.
- **Passing a struct value instead of `&decoded` to `json.Unmarshal`.** Always pass a pointer to `Unmarshal`.
- **Expecting `omitempty` to skip a zero `time.Time` struct.** `omitempty` does not omit non-empty-slice struct types; use `omitzero` (Go 1.24+) instead.

## Recap

- Exported struct fields (uppercase) are required for `encoding/json` marshaling and unmarshaling.
- Use `` `json:"name,omitzero"` `` (Go 1.24+) to rename keys and omit zero values cleanly, or `` `json:"-"` `` to skip sensitive fields.
- Always pass a pointer (`&target`) to `json.Unmarshal`.
- Use `encoding/csv` (`csv.NewReader` / `csv.NewWriter`) instead of `strings.Split` so quoted commas are parsed properly.

**You can now encode and decode JSON and CSV in Go.** Next, lesson 11.4 handles timestamps, time zones, and durations with `time`.
