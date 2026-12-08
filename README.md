# Go Learn

The content of the Go (Golang) course at <https://learn-with-will.github.io/golang/>: **64 guided lessons** across **3 tracks** and **20 chapters**, plus a balanced bank of quiz questions and a plain-English glossary. Every code snippet, test, benchmark, profile, and compiler diagnostic is verified on **Go 1.27** (`go1.27.4`).

## Course path

- **Track 1 — Foundations** (Chapters 1–7, 24 lessons): Go setup, `gofmt` & `go vet`, variables & zero values, exact integer cents, `const`/`iota`, UTF-8 strings & runes, `fmt`, `if`/`for`/`switch`, arrays/slices/maps, functions/closures/`defer`, pointers, structs/methods/embedding, plus 3 Corner Café projects.
- **Track 2 — Building real programs** (Chapters 8–15, 26 lessons): packages & `go.mod`, `cmd/` & `internal/`, implicit interfaces & typed-nil traps, error wrapping (`%w`, `errors.Is`, `errors.AsType`), `io.Reader`/`Writer`, `os.Root`, JSON/CSV/`time`, generics (incl. Go 1.27 generic methods) & `iter`, table-driven tests/`b.Loop()`/fuzzing, goroutines/`WaitGroup.Go`/channels, `select`/mutexes/worker pools/`testing/synctest`, plus the Corner Café Order Processor project.
- **Track 3 — Production Go** (Chapters 16–20, 14 lessons): `context` cancellation & causes, `net/http` routing/middleware/clients/`httptest`, escape analysis & `pprof`, reflection & struct tags, cross-compiling/`go fix`, flags/`log/slog`/graceful shutdown, troubleshooting deadlocks/races, `database/sql`, and the Corner Café Health Checker CLI capstone.

This repository holds **content only**. The site itself (lesson reader, quizzes, progress, optional sign-in) is the shared [course shell](https://github.com/learn-with-will/course-shell).

```text
course.json              name, brand colours, tracks, kinds, home copy, code languages
content/topics.json      the 20 chapters in learning order
content/lessons/*.md     one guided lesson per file (64 lessons)
content/glossary.json    plain-English definitions mapped to first-use lessons
content/legacy.json      old lesson URL redirects → guided lessons
quiz/questions.json      balanced question bank (all 5 question types)
revamp/                  diagnosis, outline, and revamp plan
prompts/                 guided authoring contract & Go 1.27 checklist
```

## Working on the course

Clone `course-shell` next to this folder, then run its commands (Node 22.18+ required):

```bash
git clone --depth 1 https://github.com/learn-with-will/course-shell.git ../course-shell
cd ../course-shell
npm ci
npm run dev -- ../golang                 # live preview at http://localhost:4200
npm run validate -- ../golang --strict   # the release gate run by CI
```

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`, which calls `course-shell`'s reusable workflow to validate in strict mode, build, and deploy to GitHub Pages.
