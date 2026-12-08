---
slug: worker-pools
title: "Worker pools and testing with synctest"
topic: concurrency-patterns
kind: task
summary: "Bound concurrency cleanly with worker pools and test time-dependent goroutines deterministically using testing/synctest."
goal: "Implement a bounded worker pool with channels and WaitGroup, and write instant deterministic concurrency tests with testing/synctest."
requires: [mutexes-and-race-detector]
aliases: []
api: ["testing/synctest", "synctest.Test", "synctest.Wait"]
tags: [concurrency, worker-pool, synctest, testing]
related: [mutexes-and-race-detector, project-cafe-order-processor]
---
## Why you need it

> **Key idea:** A **worker pool** caps active goroutines cleanly with one shared jobs channel, and **`testing/synctest`** (Go 1.25+) tests timed goroutines instantly without real sleeps.

If Corner Café receives 5,000 mobile orders in a burst, launching 5,000 unbounded goroutines at once can overwhelm databases or APIs. Instead, two or four barista workers pull tickets from one queue at a controlled pace.

And when testing concurrent delays like a 5-second timeout, `testing/synctest` runs those goroutines inside a virtual-clock bubble so tests finish in milliseconds with zero flakiness.

> **Worker pool:** a concurrency pattern where a fixed number of worker goroutines read tasks from a shared channel until it closes.

## Bounded worker pool pattern

```go
// main.go
package main
import (
	"fmt"
	"sync"
)
func main() {
	jobs, results := make(chan string, 4), make(chan string, 4)
	var wg sync.WaitGroup
	for id := range 2 {
		wg.Go(func() {
			for drink := range jobs {
				results <- fmt.Sprintf("barista-%d made %s", id+1, drink)
			}
		})
	}
	for _, d := range []string{"Espresso", "Latte", "Mocha", "Tea"} { jobs <- d }
	close(jobs); wg.Wait(); close(results)
	for r := range results { fmt.Println(r) }
}
```

**Result:**

```text
barista-2 made Latte
barista-2 made Mocha
barista-2 made Tea
barista-1 made Espresso
```

Notice the clean shutdown sequence: send all jobs → `close(jobs)` → workers exit their `range jobs` loop → `wg.Wait()` finishes → `close(results)` → drain `results`.

## Deterministic concurrency tests with `testing/synctest`

> **You might think:** Testing a `time.Sleep(5 * time.Second)` goroutine requires waiting 5 real seconds in `go test`.
>
> **Actually:** Inside **`synctest.Test`** (Go 1.25+), goroutines run in an isolated bubble with virtual time that advances instantaneously once all bubble goroutines are durably blocked!

```go
// timer_test.go
package synctestdemo
import (
	"testing"
	"testing/synctest"
	"time"
)
func DelayedReady() <-chan string {
	ch := make(chan string, 1)
	go func() { time.Sleep(5 * time.Second); ch <- "Latte ready" }()
	return ch
}
func TestDelayedReady(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		ch := DelayedReady()
		synctest.Wait()
		if got := <-ch; got != "Latte ready" {
			t.Fatalf("got %q", got)
		}
	})
}
```

Run `go test -v .`:

```text
=== RUN   TestDelayedReady
--- PASS: TestDelayedReady (0.00s)
PASS
ok  	cornercafe/synctestdemo	0.015s
```

`synctest.Wait()` pauses until all goroutines inside the bubble block, advancing the virtual 5-second sleep immediately so the test completes in 0.00s!

## Try it

**Step 1.** Save `main.go` and run `go run .` three times to watch two workers share the four drinks.

**Step 2.** Save `timer_test.go` in a `synctestdemo` module and run `go test -v .` to verify the 5-second sleep finishes in 0.00s.

**Step 3.** Change `5 * time.Second` to `30 * time.Second` inside `DelayedReady` and re-run `go test -v .`—notice it still finishes instantly.

## Common mistakes

- **Closing `results` before `wg.Wait()` finishes.** Workers still sending into `results` will panic with `send on closed channel`. Always `wg.Wait()` before closing `results`.
- **Forgetting to close `jobs` after sending all inputs.** Workers stuck in `for drink := range jobs` never return, deadlocking `wg.Wait()`.
- **Calling `time.Sleep` in normal unit tests without `synctest`.** Real sleeps make test suites slow and flaky under CI load.

## Recap

- Use a fixed pool of `wg.Go` workers reading from one shared `jobs` channel to bound concurrency.
- Shut down cleanly: send jobs → `close(jobs)` → `wg.Wait()` → `close(results)`.
- Use `testing/synctest` (`synctest.Test` and `synctest.Wait`, Go 1.25+) to test concurrent timers deterministically and instantly.

**You now know Go's core concurrency patterns.** Next, lesson 15.4 finishes Track 2 with the Corner Café concurrent order processor project.
