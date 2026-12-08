# Go Guided Course — Authoring Contract

Target toolchain: **Go 1.27** (verified locally on **Go 1.27.4**).
Running example: **Corner Café** (drinks, integer-cent prices, orders, inventory, daily logs, receipts, suppliers).
Primary sources: `go.dev/ref/spec`, `go.dev/doc/effective_go`, `pkg.go.dev/std`, `go.dev/ref/mem`, `go.dev/ref/mod`, `go.dev/doc/devel/release`.

## 1. Non-negotiable verification rules
1. **Compile and run every Go snippet** on Go 1.27.4 before writing it into a lesson. Never guess stdout, benchmark output, or compiler errors.
2. **Run every Common Mistake / Fix-it snippet** to copy verbatim compiler diagnostics and panic messages.
3. **Note on `-race`:** On hosts without a C compiler (`gcc`), `go test -race` cannot run (`go: -race requires cgo`); compile and run the test normally and cite `go.dev/doc/articles/race_detector` when explaining `-race` output without inventing machine addresses.
4. **Never pad prose.** Target ~700–1,200 words (4–8 min) for `concept`/`task` lessons and ~900–1,400 words for `build` projects (validator max: 3,000 words / 16 code blocks of ≤ 25 lines; `build`: 3,500 / 20).
5. **Track 1 readability:** average sentence ≤ 18 words, zero sentences > 30 words (`course-shell/scripts/writing-notes.mjs`). Define every new term on first use with `> **Term:** ...` and register it in `content/glossary.json`.
6. **No forward references:** never assume a concept taught in a later lesson.

## 2. Guided lesson structure
Front-matter fields: `slug`, `title` (concise noun, ≤ 60 chars, no backticks or unescaped quotes), `topic`, `kind` (`concept` | `task` | `build` | `troubleshoot`), `summary` (≤ 160 chars, ends with punctuation), `goal` (≤ 160 chars, capital letter, ends with `.`), `requires` (0–4 earlier slugs), `aliases` (`[]`), `api` (optional, 0–3 items), `tags` (1–6), `related` (0–4).

Section frames:
- `concept`: `## Why you need it` → noun sections → `## Common mistakes` (1–5 bullets) → `## Recap` (3–6 bullets) → closing bridge.
- `task`: `## Why you need it` → noun sections → `## Try it` → `## Common mistakes` → `## Recap` → closing bridge.
- `build`: `## What you'll build` → `## Steps` (≥ 2 numbered steps) → `## Check your work` → `## Solution` → `## Recap`.
- `troubleshoot`: `## What you see` → `## Why it happens` → `## How to fix it` → `## Recap`.

Shell visual features:
- `> **Key idea:** ... **bold** ...` at the top of major sections.
- `> **You might think:** ...` + `> **Actually:** ...` misconception cards.
- File tabs: start Go code blocks with `// path/to/file.go`. Adjacent file-named blocks merge into clickable tabs.
- Diagrams: `flow`, `sequence` (with `@steps` + `= caption` where helpful), and `tree` — only when the structure genuinely benefits.

## 3. High-risk Go facts checklist
- **Arrays vs slices:** `[N]T` is a fixed-size value copied on assignment; `[]T` is a 3-word header `{pointer, len, cap}` sharing its backing array. Always assign `s = append(s, x)`.
- **Maps:** Iteration order is randomized. Missing key returns zero value; use `v, ok := m[k]`. Writing to a `nil` map panics. Concurrent map read/write crashes the runtime.
- **Strings:** Immutable UTF-8 bytes. `len(s)` returns bytes; `s[i]` is a `byte`; `for i, r := range s` yields runes with byte offset `i`.
- **`defer`:** Arguments evaluate when `defer` executes; calls run LIFO when the enclosing function returns.
- **Receivers & method sets:** `T` has value-receiver methods; `*T` has both value and pointer-receiver methods. Only `*T` satisfies an interface requiring a pointer-receiver method.
- **Typed nil in an interface:** Returning a `nil` `*MyError` as `error` produces a non-nil interface `(type=*MyError, value=nil)`. Always return literal `nil`.
- **Channels:** Receiving from closed returns `(zero, false)`. Sending to closed or closing nil/closed panics. Send/receive on nil blocks forever.
- **Exact version gates:**
  - Error wrapping (`%w`, `errors.Is`, `errors.As`): **Go 1.13+**
  - Modules default mode: **Go 1.16+**
  - Generics & `any` alias: **Go 1.18+**
  - `min`, `max`, `clear`, `slices`, `maps`, `log/slog`: **Go 1.21+**
  - Per-iteration loop variables, `for range n`, `net/http.ServeMux` method/path patterns: **Go 1.22+**
  - Range-over-func iterators & `iter` package: **Go 1.23+**
  - `omitzero` JSON tag, `os.Root`, `testing.B.Loop()`, `testing.T.Context()`: **Go 1.24+**
  - `sync.WaitGroup.Go`, `testing/synctest`: **Go 1.25+**
  - `new(expr)`, `errors.AsType`: **Go 1.26+**
  - Generic methods on concrete types (interfaces still cannot declare generic methods), `uuid`, `encoding/json/v2`: **Go 1.27+**

## 4. Quiz hygiene
- ≥ 8 questions per chapter (target 9–11), covering every lesson.
- Zero raw Markdown backticks in `prompt`, `options`, `items`, `pairs`, or `explanation`.
- Balance `single-choice` answers evenly across `a`, `b`, `c`, `d` (~25% each) and vary `multiple-choice` answer sets.
