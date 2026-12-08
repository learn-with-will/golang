# Go Course Outline (Guided, Noun-Based Topics)

Target: **Go 1.27.4**. Running example: **Corner Café**.

**Totals:** 3 tracks, 20 chapters, 64 lessons (`20 concept`, `38 task`, `5 build`, `1 troubleshoot`). Remaps all 24 legacy entries (`lesson-01`..`lesson-24`).

## Track 1: Foundations (`foundations`, beginner)

### 1. Go and your setup (`getting-started`)
_What Go is, how it compiles to a single native binary, and how to set up and check your workspace._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 1.1 | What Go is | `what-is-go` | concept | `lesson-01` |
| 1.2 | Installing Go and the toolchain | `go-setup-and-toolchain` | task | `lesson-02` |
| 1.3 | Formatting with gofmt and vetting with go vet | `formatting-and-vetting` | task | `lesson-02` |

### 2. Variables, values and basic types (`variables-and-types`)
_Declaring variables, zero values, exact integer cents, explicit conversions, and iota constants._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 2.1 | Variables and zero values | `variables-and-zero-values` | concept | `lesson-03` |
| 2.2 | Numbers, booleans and explicit conversions | `numbers-and-conversions` | concept | `lesson-03` |
| 2.3 | Constants and iota | `constants-and-iota` | task | `lesson-03` |

### 3. Strings, runes and formatting (`strings-and-formatting`)
_UTF-8 strings versus runes, standard string utilities, fmt verbs, and a café receipt formatter._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 3.1 | Strings, bytes and runes | `strings-bytes-and-runes` | concept | `lesson-16` |
| 3.2 | Splitting, joining and building strings | `string-utilities` | task | `lesson-16` |
| 3.3 | Formatting output with fmt | `formatting-with-fmt` | task | `lesson-16` |
| 3.4 | Project: the café receipt formatter | `project-receipt-formatter` | build | *(new)* |

### 4. Control flow (`control-flow`)
_Branching with if (including init statements), Go's single for loop, and clean switch blocks._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 4.1 | Conditionals and if statements | `conditionals-and-if` | concept | `lesson-05` |
| 4.2 | Loops with for and range | `for-loops` | task | `lesson-05` |
| 4.3 | Switch statements | `switch-statements` | task | `lesson-05` |

### 5. Arrays, slices and maps (`collections`)
_Fixed-size arrays, slice headers and append rules, maps with comma-ok, and a menu tracker._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 5.1 | Fixed-size arrays | `arrays` | concept | `lesson-06` |
| 5.2 | Slices, capacity and append | `slices-and-append` | task | `lesson-06` |
| 5.3 | Maps and the comma-ok idiom | `maps` | task | `lesson-06` |
| 5.4 | Project: the menu and stock tracker | `project-menu-tracker` | build | *(new)* |

### 6. Functions and pointers (`functions-and-pointers`)
_Multiple returns, variadic arguments, closures, defer cleanup, and passing pointers safely._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 6.1 | Functions and multiple return values | `defining-functions` | task | `lesson-04` |
| 6.2 | Variadic functions, closures and defer | `variadic-closures-and-defer` | task | `lesson-04` |
| 6.3 | Pointers and passing by value | `pointers` | concept | `lesson-04` |

### 7. Structs and methods (`structs-and-methods`)
_Model domain records with structs, attach value and pointer receivers, embed types, and build a CLI._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 7.1 | Defining and initializing structs | `defining-structs` | concept | `lesson-07` |
| 7.2 | Methods and value vs pointer receivers | `methods-and-receivers` | task | `lesson-07` |
| 7.3 | Struct embedding and composition | `struct-embedding` | concept | `lesson-07` |
| 7.4 | Project: Corner Café order calculator | `project-cafe-order-cli` | build | *(new)* |

## Track 2: Building real programs (`real-programs`, intermediate)

### 8. Packages and modules (`packages-and-modules`)
_Organize packages, manage exported names, configure go.mod, and structure Go projects._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 8.1 | Packages and exported identifiers | `packages-and-exports` | concept | `lesson-08` |
| 8.2 | Modules and go.mod | `modules-and-go-mod` | task | `lesson-08` |
| 8.3 | Project layout with cmd and internal | `project-layout` | concept | `lesson-08` |

### 9. Interfaces (`interfaces`)
_Implicitly satisfied interfaces, (type, value) internals, typed-nil pitfalls, and type switches._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 9.1 | Implicit interfaces and composition | `interfaces` | concept | `lesson-09` |
| 9.2 | Interface values, any and typed nil | `interface-values-and-nil` | concept | `lesson-09` |
| 9.3 | Type assertions and type switches | `type-assertions-and-switches` | task | `lesson-09` |

### 10. Errors (`errors`)
_Errors as ordinary values, wrapping with %w, errors.Is/As/AsType, and panic vs recover._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 10.1 | Errors as values | `errors-as-values` | task | `lesson-10` |
| 10.2 | Wrapping and inspecting errors | `wrapping-and-inspecting-errors` | task | `lesson-10` |
| 10.3 | Panic and recover | `panic-and-recover` | concept | `lesson-10` |

### 11. Files, I/O and data formats (`files-and-data`)
_Composable io.Reader/Writer streams, safe directory roots with os.Root, JSON, CSV, and time._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 11.1 | Streams with io.Reader and io.Writer | `io-readers-and-writers` | concept | `lesson-16` |
| 11.2 | Files, directories and os.Root | `files-and-paths` | task | `lesson-16` |
| 11.3 | JSON and CSV data | `json-and-csv` | task | `lesson-16` |
| 11.4 | Dates, durations and formatting time | `time-and-durations` | task | `lesson-16` |

### 12. Generics and iterators (`generics-and-iterators`)
_Type parameters, constraints, Go 1.27 generic methods, slices/maps helpers, and iter.Seq._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 12.1 | Type parameters and constraints | `generics` | concept | `lesson-15` |
| 12.2 | Generic types and methods | `generic-types-and-constraints` | task | `lesson-15` |
| 12.3 | Standard slices, maps and iter | `slices-maps-and-iter` | task | `lesson-15` |

### 13. Testing and benchmarks (`testing`)
_Table-driven unit tests, interface test doubles, coverage, b.Loop() benchmarks, and fuzzing._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 13.1 | Unit tests and table-driven subtests | `unit-and-table-tests` | task | `lesson-14` |
| 13.2 | Test doubles, temp dirs and coverage | `test-doubles-and-coverage` | task | `lesson-14` |
| 13.3 | Benchmarks, examples and fuzz tests | `benchmarks-and-fuzzing` | task | `lesson-14` |

### 14. Goroutines and channels (`goroutines-and-channels`)
_Lightweight goroutines, WaitGroup.Go synchronization, and unbuffered vs buffered channels._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 14.1 | Goroutines and the scheduler | `goroutines` | concept | `lesson-11` |
| 14.2 | Coordinating tasks with sync.WaitGroup | `waitgroups` | task | `lesson-11` |
| 14.3 | Channels and closing rules | `channels` | task | `lesson-12` |

### 15. Synchronization and concurrency patterns (`concurrency-patterns`)
_Multiplexing with select, mutexes, race detection, worker pools, and deterministic synctest._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 15.1 | Multiplexing and timeouts with select | `select-and-timeouts` | task | `lesson-13` |
| 15.2 | Mutexes, atomics and the race detector | `mutexes-and-race-detector` | task | `lesson-13` |
| 15.3 | Worker pools and testing with synctest | `worker-pools` | task | `lesson-13` |
| 15.4 | Project: Corner Café order processor | `project-cafe-order-processor` | build | *(new)* |

## Track 3: Production Go (`production`, advanced)

### 16. Context and cancellation (`context`)
_Propagate cancellation signals, deadlines, causes, and request-scoped values cleanly._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 16.1 | Context cancellation and deadlines | `context` | concept | `lesson-17` |
| 16.2 | Timeouts, causes and context values | `context-timeouts-and-values` | task | `lesson-17` |

### 17. HTTP services and clients (`http-services`)
_Build net/http servers with Go 1.22+ ServeMux routing, middleware, timeouts, and clients._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 17.1 | HTTP handlers and ServeMux routing | `http-handlers-and-routing` | task | `lesson-18` |
| 17.2 | Middleware and production http.Server | `http-middleware-and-server` | task | `lesson-18` |
| 17.3 | HTTP clients and httptest | `http-clients` | task | `lesson-18` |

### 18. Memory, profiling and reflection (`performance-and-reflection`)
_Stack vs heap escape analysis, the garbage collector, CPU/memory profiling, and reflection._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 18.1 | Memory model, escape analysis and GC | `memory-and-gc` | concept | `lesson-19` |
| 18.2 | Profiling with pprof | `profiling` | task | `lesson-20` |
| 18.3 | Reflection and struct tags | `reflection-and-tags` | concept | `lesson-21` |

### 19. Shipping and production operations (`shipping-and-production`)
_Semantic versioning, cross-compilation, flag/env config, log/slog, and graceful shutdown._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 19.1 | Versioning and cross-compiling binaries | `modules-and-distribution` | task | `lesson-22` |
| 19.2 | Configuration and structured logging with slog | `config-and-slog` | task | `lesson-23` |
| 19.3 | Graceful shutdown and OS signals | `graceful-shutdown` | task | `lesson-23` |

### 20. Debugging and final capstone (`debugging-and-capstone`)
_Diagnose deadlocks, races, and nil traps; query databases; and ship a concurrent health checker._
| # | Lesson | Slug | Kind | Legacy source |
|---|---|---|---|---|
| 20.1 | Diagnosing deadlocks, races and nil traps | `debugging-go-programs` | troubleshoot | *(new)* |
| 20.2 | SQL databases with database/sql | `database-sql` | task | *(new)* |
| 20.3 | Project: Corner Café health checker CLI | `project-cafe-health-checker` | build | `lesson-24` |
