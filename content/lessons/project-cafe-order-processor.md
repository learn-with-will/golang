---
slug: project-cafe-order-processor
title: "Project: Corner Café order processor"
topic: concurrency-patterns
kind: build
summary: "Build and test a multi-file concurrent Corner Café batch order processor using a worker pool, sync.Mutex, and WaitGroup."
goal: "Combine channels, WaitGroup.Go, and sync.Mutex into a tested concurrent order processor module."
requires: [worker-pools]
aliases: []
tags: [project, concurrency, worker-pool, testing]
related: [worker-pools, context]
---
## What you'll build

> **Key idea:** Combine a **bounded worker pool**, **`sync.Mutex`**, and **unit tests** into one tested `cornercafe/proc` package.

A three-file concurrent order processor (`processor.go`, `main.go`, `processor_test.go`) in a `proc` folder that processes a batch of café orders across `N` workers and verifies totals with `go test`:

```text
=== RUN   TestProcessBatch
--- PASS: TestProcessBatch (0.00s)
PASS
ok  	cornercafe/proc	0.014s
Processed 4 orders, revenue $16.50
```

- `ProcessBatch(orders []Order, workers int) (int, int)` feeds orders into a `jobs` channel.
- `workers` concurrent goroutines launched via `wg.Go` aggregate total `count` and `revenue` safely under a `sync.Mutex`.
- `processor_test.go` verifies correctness automatically.

## Steps

**Step 1. Initialize the module and create `processor.go`.** Create a `proc` folder and run `go mod init cornercafe/proc`. Define `Order` (`ID int`, `Drink string`, `PriceCents int`).

**Step 2. Implement `ProcessBatch`.** Create `jobs := make(chan Order, len(orders))`, a `sync.Mutex`, `count` and `revenue` ints, and `var wg sync.WaitGroup`. Launch `workers` workers via `wg.Go`, each ranging over `jobs` and locking `mu` to increment `count` and add `o.PriceCents` to `revenue`. Send all `orders`, `close(jobs)`, call `wg.Wait()`, and return `(count, revenue)`.

**Step 3. Write `main.go` and `processor_test.go`.** In `main.go`, pass four Corner Café orders (`300`, `475`, `525`, `350` cents) with `2` workers and print formatted revenue. In `processor_test.go`, test `ProcessBatch` on two orders (`300` and `450` cents) and assert `(2, 750)`.

**Step 4. Verify with `go vet`, `go test`, and `go run`.** Run `go vet .`, `go test -v .`, and `go run .` from inside `proc`.

## Check your work

1. Run `go vet .` and verify zero warnings.
2. Run `go test -v .` and confirm `TestProcessBatch` passes.
3. Run `go run .` and confirm `Processed 4 orders, revenue $16.50`.

## Solution

```go
// processor.go
package main
import "sync"
type Order struct {
	ID, PriceCents int
	Drink          string
}
func ProcessBatch(orders []Order, workers int) (count, revenue int) {
	jobs := make(chan Order, len(orders))
	var mu sync.Mutex
	var wg sync.WaitGroup
	for range workers {
		wg.Go(func() {
			for o := range jobs {
				mu.Lock(); count++; revenue += o.PriceCents; mu.Unlock()
			}
		})
	}
	for _, o := range orders { jobs <- o }
	close(jobs); wg.Wait()
	return count, revenue
}
```

```go
// main.go
package main

import "fmt"

func main() {
	batch := []Order{
		{ID: 1, Drink: "Espresso", PriceCents: 300},
		{ID: 2, Drink: "Oat Latte", PriceCents: 475},
		{ID: 3, Drink: "Mocha", PriceCents: 525},
		{ID: 4, Drink: "Tea", PriceCents: 350},
	}
	count, rev := ProcessBatch(batch, 2)
	fmt.Printf("Processed %d orders, revenue $%d.%02d\n", count, rev/100, rev%100)
}
```

```go
// processor_test.go
package main

import "testing"

func TestProcessBatch(t *testing.T) {
	batch := []Order{
		{ID: 1, Drink: "Espresso", PriceCents: 300},
		{ID: 2, Drink: "Latte", PriceCents: 450},
	}
	count, rev := ProcessBatch(batch, 2)
	if count != 2 || rev != 750 {
		t.Fatalf("got (%d, %d), want (2, 750)", count, rev)
	}
}
```

## Recap

- Bounded worker pools keep concurrent resource usage predictable under bursts.
- `sync.Mutex` guards shared counters cleanly when multiple workers update totals.
- Putting tests in `processor_test.go` verifies concurrent behavior quickly with `go test`.

**You have finished Track 2 (Building real programs).** Next, Track 3 opens with Chapter 16 on `context` cancellation and deadlines for production Go services.
