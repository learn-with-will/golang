---
slug: time-and-durations
title: "Dates, durations and formatting time"
topic: files-and-data
kind: task
summary: "Measure intervals with time.Duration, format and parse timestamps using Go's reference layout, and handle time zones."
goal: "Format and parse timestamps with Go's 2006-01-02 reference layout and compute elapsed intervals safely with time.Duration."
requires: [json-and-csv]
aliases: []
api: ["time.Now", "time.Parse", "time.Duration"]
tags: [time, durations, formatting, stdlib]
related: [json-and-csv, generics]
---
## Why you need it

> **Key idea:** Go formats and parses timestamps using one concrete **reference time** (`Mon Jan 2 15:04:05 MST 2006`), not `%Y-%m-%d` codes.

Corner Café logs order timestamps, calculates shift lengths, and enforces request timeouts. Using raw integers for seconds or minutes quickly creates unit bugs (`5` seconds vs `5` milliseconds).

Go's `time` package makes units explicit with `time.Duration` and formats dates by example instead of cryptic format letters.

> **time.Duration:** a strongly typed integer nanosecond count representing an elapsed span of time (such as `5 * time.Second`).

> **Reference time:** Go's fixed example timestamp (`2006-01-02 15:04:05`) used as a visual template for formatting and parsing dates.

## Go's reference layout (`2006-01-02 15:04:05`)

> **You might think:** Writing `t.Format("YYYY-MM-DD")` formats a Go date like in other languages.
>
> **Actually:** `t.Format("YYYY-MM-DD")` prints literal `"YYYY-MM-DD"`. Write the reference numbers (`1` = month, `2` = day, `3` = 3 PM / `15` = 24h hour, `4` = minute, `5` = second, `2006` = year).

| Component | Reference layout piece | Output example |
|---|---|---|
| 4-digit year | `2006` | `2026` |
| Month | `01` or `Jan` | `12` or `Dec` |
| Day | `02` or `Mon` | `08` or `Tue` |
| 24h / 12h time | `15:04` or `3:04 PM` | `07:30` or `7:30 AM` |
| Standard API format | `time.RFC3339` | `2026-12-08T07:30:00Z` |

```go
// main.go
package main

import (
	"fmt"
	"time"
)

func main() {
	openAt, err := time.Parse("2006-01-02 15:04", "2026-12-08 07:30")
	if err != nil {
		panic(err)
	}
	closeAt := openAt.Add(9 * time.Hour)
	fmt.Println("Opens:", openAt.Format("Mon 3:04 PM"))
	fmt.Println("Shift:", closeAt.Sub(openAt))
}
```

**Result:**

```text
Opens: Tue 7:30 AM
Shift: 9h0m0s
```

Notice how `openAt.Add(9 * time.Hour)` and `closeAt.Sub(openAt)` keep time arithmetic readable and unit-safe. Also, `time.Now()` carries a monotonic clock reading so `time.Since(start)` measures elapsed time accurately even if the OS wall clock adjusts.

## Try it

**Step 1.** Save the `time.Parse` snippet above in `main.go` and run `go vet .` and `go run .`.

**Step 2.** Format `openAt` using `openAt.Format(time.RFC3339)` and verify it prints `2026-12-08T07:30:00Z`.

**Step 3.** Load a time zone with `loc, err := time.LoadLocation("UTC")` (or `"America/New_York"`) and convert `openAt.In(loc)`.

## Common mistakes

- **Using `YYYY-MM-DD` instead of `2006-01-02`.** Go treats `YYYY` as plain text; always use the `2006-01-02 15:04:05` reference layout or built-in constants like `time.RFC3339`.
- **Comparing `time.Time` values with `==` instead of `t1.Equal(t2)`.** Two instants representing the same moment in different time zones (or with vs without a monotonic clock reading) are unequal under `==`, while `t1.Equal(t2)` compares the actual instant.
- **Passing a raw `5` where a `time.Duration` is needed.** Write `5 * time.Second` or `500 * time.Millisecond` so units are unmistakable.

## Recap

- Express intervals with `time.Duration` constants (`time.Second`, `time.Hour`) rather than raw integers.
- Format and parse timestamps using Go's `2006-01-02 15:04:05` reference time or `time.RFC3339`.
- Compare two instants with `t1.Equal(t2)` instead of `==`.
- Store and exchange timestamps in UTC (`t.UTC()`), converting to local zones only for display.

**You have finished Chapter 11.** Next, Chapter 12 introduces generics, Go 1.27 generic methods, and range-over-func iterators.
