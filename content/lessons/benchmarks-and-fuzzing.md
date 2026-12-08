---
slug: benchmarks-and-fuzzing
title: "Benchmarks, examples and fuzz tests"
topic: testing
kind: task
summary: "Measure speed and allocations with b.Loop() benchmarks, verify docs with Example tests, and hunt edge cases with go test -fuzz."
goal: "Write Go benchmarks with b.Loop(), runnable Example tests, and FuzzXxx tests to verify performance and edge cases."
requires: [test-doubles-and-coverage]
aliases: []
api: ["testing.B", "b.Loop()", "testing.F"]
tags: [testing, benchmarks, fuzzing, performance]
related: [test-doubles-and-coverage, goroutines]
---
## Why you need it

> **Key idea:** `go test` also runs **benchmarks** (`b.Loop()`), compiles **`Example` docs**, and mutates inputs automatically with **built-in fuzzing** (`testing.F`).

At Corner Café, an allocation-heavy receipt builder slows down under heavy rush traffic, and hand-picked unit test inputs might miss strange negative numbers or malformed strings.

Go builds benchmarking, executable documentation examples, and coverage-guided fuzz testing straight into `testing`.

> **Benchmark:** a `func BenchmarkXxx(b *testing.B)` test that measures nanoseconds and heap allocations per operation under `-bench`.

> **Fuzz test:** a `func FuzzXxx(f *testing.F)` test that mutates seed inputs automatically to discover edge cases, panics, or broken invariants.

## Benchmarks with `b.Loop()`, `Example` tests, and fuzzing

```go
// receipt_test.go
package cafetest

import (
	"fmt"
	"testing"
)

func BenchmarkApplyTax(b *testing.B) {
	for b.Loop() {
		ApplyTax(1600, 8)
	}
}

func ExampleApplyTax() {
	fmt.Println(ApplyTax(1000, 8))
	// Output: 1080
}
```

```go
// receipt_test.go (continued)
func FuzzApplyTax(f *testing.F) {
	f.Add(1000, 8)
	f.Add(0, 0)
	f.Fuzz(func(t *testing.T, sub, pct int) {
		if sub >= 0 && pct >= 0 && sub < 1_000_000 && pct <= 100 {
			if got := ApplyTax(sub, pct); got < sub {
				t.Fatalf("tax reduced total: %d < %d", got, sub)
			}
		}
	})
}
```

Run benchmarks with allocation stats (`-benchmem`):

```bash
go test -bench=BenchmarkApplyTax -benchmem .
```

**Result:**

```text
BenchmarkApplyTax-20    	1000000000	         0.5381 ns/op	       0 B/op	       0 allocs/op
PASS
```

Note that timings depend on your hardware (`0.5381 ns/op` on one machine; yours will differ), while `0 B/op` and `0 allocs/op` show zero heap allocations across every CPU.

Also run fuzzing for 1 second (`go test -fuzz=FuzzApplyTax -fuzztime=1s .`):

```text
fuzz: elapsed: 1s, execs: 327160 (299353/sec), new interesting: 1 (total: 3)
PASS
```

> **You might think:** `// Output:` comments in `Example` functions are ignored text like regular comments.
>
> **Actually:** When an `Example` function contains an `// Output:` comment, `go test` runs the function and **fails the test** if standard output does not match!

## Try it

**Step 1.** Add `BenchmarkApplyTax`, `ExampleApplyTax`, and `FuzzApplyTax` to `receipt_test.go` in `cafetest`.

**Step 2.** Run `go test -bench=. -benchmem .` and inspect `ns/op` and `allocs/op`.

**Step 3.** Run `go test -fuzz=FuzzApplyTax -fuzztime=1s .` and watch Go explore hundreds of thousands of inputs automatically.

## Common mistakes

- **Using the old `for i := 0; i < b.N; i++` loop when `b.Loop()` (Go 1.24+) is cleaner and safer.** `for b.Loop()` excludes one-time setup before the loop automatically and prevents the compiler from optimizing away pure calls inside the loop body.
- **Letting `Example` functions omit `// Output:`.** Without `// Output:`, `go test` compiles the example but never executes it.
- **Forgetting `-fuzztime` when running `go test -fuzz` in scripts.** Without `-fuzztime=10s`, fuzzing runs indefinitely until a failure is found or you press Ctrl+C.

## Recap

- Write benchmarks as `func BenchmarkXxx(b *testing.B)` looping with `for b.Loop()` (Go 1.24+) and run with `-benchmem`.
- Add `// Output:` comments to `Example` functions so `go test` verifies documented output automatically.
- Write `func FuzzXxx(f *testing.F)` tests to discover edge cases beyond hand-picked inputs; seed cases always run during regular `go test`.

**You have finished Chapter 13.** Next, Chapter 14 introduces Go's signature strength: lightweight concurrent tasks, synchronization, and message passing.
