---
slug: profiling
title: "Profiling with pprof"
topic: performance-and-reflection
kind: task
summary: "Capture CPU and memory profiles from Go benchmarks or services, and locate real hotspots with go tool pprof."
goal: "Collect CPU and heap profiles using go test and inspect top allocations and CPU hotspots with go tool pprof."
requires: [memory-and-gc]
aliases: []
api: ["go tool pprof", "-cpuprofile", "-memprofile"]
tags: [profiling, pprof, benchmarks, performance]
related: [memory-and-gc, reflection-and-tags]
---
## Why you need it

> **Key idea:** Never optimize by guessing—**measure first** with **`go test -benchmem`** and **`go tool pprof`**, fix the real hotspot, then **re-measure**.

Corner Café's receipt generator slows down under peak load. Rather than rewriting unrelated code, you want exact proof of which function burns CPU time and allocates heap memory.

Go includes `pprof` profiling directly inside the standard toolchain and runtime (`net/http/pprof` for live servers, `-cpuprofile` and `-memprofile` for benchmarks).

> **pprof:** Go's built-in profiler format and inspection tool (`go tool pprof`) for analyzing CPU time, heap allocations, and blocking hotspots.

## Collecting and comparing profiles

Compare naive `+=` string concatenation (`buildSlow`) against `strings.Builder` (`buildFast`) in `receipt_test.go`:

```go
// receipt_test.go
package prof

import (
	"strconv"
	"strings"
	"testing"
)

func buildSlow(n int) string {
	s := ""
	for i := range n { s += strconv.Itoa(i) }
	return s
}

func buildFast(n int) string {
	var b strings.Builder
	for i := range n { b.WriteString(strconv.Itoa(i)) }
	return b.String()
}

func BenchmarkSlow(b *testing.B) { for b.Loop() { buildSlow(200) } }
func BenchmarkFast(b *testing.B) { for b.Loop() { buildFast(200) } }
```

Run benchmarks while capturing CPU and memory profiles:

```bash
go test -bench=. -benchmem -cpuprofile=cpu.out -memprofile=mem.out .
```

**Result:**

```text
BenchmarkSlow-20    	   75657	     15993 ns/op	   45632 B/op	     299 allocs/op
BenchmarkFast-20    	  436510	      2797 ns/op	    1344 B/op	     107 allocs/op
```

Now inspect the top functions in `cpu.out` using `go tool pprof -top -nodecount=6 cpu.out`:

```text
      flat  flat%   sum%        cum   cum%
     350ms 11.18% 11.18%      530ms 16.93%  runtime.mallocgcTinySC2
     230ms  7.35% 18.53%      230ms  7.35%  runtime.memmove
     140ms  4.47% 23.00%     1050ms 33.55%  internal/strconv.FormatInt
     120ms  3.83% 26.84%      700ms 22.36%  runtime.slicebytetostring
     110ms  3.51% 30.35%      240ms  7.67%  strings.(*Builder).WriteString
```

Notice `runtime.memmove` and `runtime.mallocgcTinySC2` at the top—concatenating strings in a loop forced `45,632 B/op` (`299` allocations), whereas `strings.Builder` cut allocations by nearly `97%` (`1,344 B/op`) on the same machine!

> **You might think:** Running `pprof` requires complex third-party agents or recompiling with special debug flags.
>
> **Actually:** Go compiles profiling support into every binary. In HTTP services, importing `_ "net/http/pprof"` on a private internal admin server exposes `/debug/pprof/` endpoints immediately.

## Try it

**Step 1.** Create a `prof` module with `receipt_test.go` above and run `go test -bench=. -benchmem -cpuprofile=cpu.out .`.

**Step 2.** Run `go tool pprof -top cpu.out` and `go tool pprof -list=buildSlow cpu.out` to inspect line-by-line CPU samples inside `buildSlow`.

**Step 3.** Re-run `go tool pprof -alloc_space -top mem.out` after profiling `mem.out` to inspect total bytes allocated.

## Common mistakes

- **Exposing `_ "net/http/pprof"` on a public internet-facing mux.** `net/http/pprof` registers routes on `http.DefaultServeMux` and exposes runtime internals; bind it only to `localhost` or a private admin port.
- **Optimizing code before profiling.** Humans routinely guess wrong about where CPU time goes; let `pprof` point to the top cumulative (`cum%`) and `flat%` functions.
- **Leaving out `-benchmem` when hunting GC pauses.** Memory allocation counts (`allocs/op`) often explain latency spikes better than CPU nanoseconds alone.

## Recap

- Follow the loop: benchmark (`-benchmem`) → profile (`-cpuprofile`/`-memprofile`) → fix top hotspot → re-measure.
- Inspect profiles with `go tool pprof -top`, `-list=<func>`, or `-http=:8081` for interactive flame graphs.
- Keep `net/http/pprof` restricted to internal admin listeners, never public routers.

**You can now measure and profile Go programs.** Next, lesson 18.3 inspects runtime types and struct tags using Go's `reflect` package.
