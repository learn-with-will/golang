---
slug: unit-and-table-tests
title: "Unit tests and table-driven subtests"
topic: testing
kind: task
summary: "Write Go tests in _test.go files, organize cases cleanly with table-driven subtests (t.Run), and use t.Context()."
goal: "Write idiomatic table-driven Go unit tests using testing.T, t.Run subtests, t.Helper, and t.Context."
requires: [slices-maps-and-iter]
aliases: []
api: ["testing.T", "t.Run", "t.Context()"]
tags: [testing, table-driven, subtests, unit-tests]
related: [slices-maps-and-iter, test-doubles-and-coverage]
---
## Why you need it

> **Key idea:** Go ships a full test runner via **`go test`**—put tests in `*_test.go` files and group cases into **table-driven subtests** with `t.Run`.

Corner Café's tax calculator needs checks for standard subtotals, rounding edge cases, and negative inputs. Writing three separate `TestTax1`, `TestTax2`, `TestTax3` functions repeats setup code over and over.

Go's `testing` package lets one slice of test cases drive clean, individually named subtests with zero third-party assertion frameworks.

> **Table-driven test:** a Go test pattern storing inputs and expected outputs in a slice of structs and running each case as a named `t.Run` subtest.

## Writing `*_test.go` and table-driven tests

Test files end in `_test.go` and live beside the code they test. Functions must start with `Test` followed by an uppercase letter (`func TestApplyTax(t *testing.T)`).

```go
// receipt.go
package cafetest

func ApplyTax(subtotalCents, percent int) int {
	if subtotalCents < 0 || percent < 0 {
		return 0
	}
	return subtotalCents + (subtotalCents*percent+50)/100
}
```

```go
// receipt_test.go
package cafetest

import "testing"

func TestApplyTax(t *testing.T) {
	tests := []struct {
		name     string
		subtotal int
		percent  int
		want     int
	}{
		{name: "standard", subtotal: 1000, percent: 8, want: 1080},
		{name: "rounded", subtotal: 475, percent: 8, want: 513},
		{name: "negative", subtotal: -50, percent: 8, want: 0},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			if got := ApplyTax(tc.subtotal, tc.percent); got != tc.want {
				t.Errorf("ApplyTax(%d, %d) = %d, want %d", tc.subtotal, tc.percent, got, tc.want)
			}
		})
	}
}
```

Run `go test -v .`:

```text
=== RUN   TestApplyTax
=== RUN   TestApplyTax/standard
=== RUN   TestApplyTax/rounded
=== RUN   TestApplyTax/negative
--- PASS: TestApplyTax (0.00s)
    --- PASS: TestApplyTax/standard (0.00s)
    --- PASS: TestApplyTax/rounded (0.00s)
    --- PASS: TestApplyTax/negative (0.00s)
PASS
ok  	cornercafe/cafetest	0.021s
```

Notice the Go helpers that make tests even cleaner:
- **`t.Errorf` vs `t.Fatalf`:** `Errorf` marks the subtest failed and keeps checking remaining assertions; `Fatalf` stops that subtest immediately (good when a nil result would panic on the next line).
- **`t.Helper()`:** put `t.Helper()` at the top of test assertion helpers so failure line numbers point to the caller, not inside the helper.
- **`t.Context()` (Go 1.24+):** returns a cancellation context tied to the test's lifetime—canceled automatically right before `t.Cleanup` handlers run.

> **You might think:** You must rebind `tc := tc` inside `for _, tc := range tests` before calling `t.Parallel()`.
>
> **Actually:** Since **Go 1.22**, loop variables are scoped per iteration automatically, so `t.Run` closures capture each case safely without `tc := tc`.

## Try it

**Step 1.** Create a `cafetest` module, save `receipt.go` and `receipt_test.go` above, and run `go test -v .`.

**Step 2.** Run just one subtest by name with `go test -v -run TestApplyTax/rounded .`.

**Step 3.** Add a `"zero"` case (`subtotal: 0, percent: 8, want: 0`) to `tests` and confirm all four subtests pass.

## Common mistakes

- **Naming a test `func testApplyTax(t *testing.T)` with a lowercase `t`.** `go test` ignores unexported functions; the name after `Test` must begin with an uppercase letter (or digit/underscore).
- **Printing `"failed: %v"` instead of `"got ..., want ..."`.** Good Go test failures always state the function arguments, actual `got`, and expected `want`.
- **Running `go test` in a subfolder without `./...`.** `go test .` tests only the current package; run `go test ./...` to test every package in the module.

## Recap

- Put unit tests in `*_test.go` files with exported `func TestXxx(t *testing.T)` signatures.
- Use table-driven tests with `t.Run` subtests to test many cases without duplicated setup.
- Use `t.Errorf` to report failures and continue, `t.Fatalf` to abort on fatal prerequisites, and `t.Helper()` in shared helpers.
- Use `t.Context()` (Go 1.24+) when testing code that accepts a cancellation context.

**You can now write table-driven Go unit tests.** Next, lesson 13.2 uses interfaces for in-memory fakes, `t.TempDir()`, and coverage reports.
