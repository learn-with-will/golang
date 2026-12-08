# Go Course: Revamp Plan

Approved, 2026-12-08. Goal: rebuild the Go course in the **guided** format modeled on `python/` — an ordered path of tracks and chapters, noun-based chapter and lesson titles, complete topic lessons written in plain English, one cohesive running example (**Corner Café**), rich `@steps` interactive diagrams, a plain-English glossary, evenly balanced quizzes across all 5 question types, and every code snippet, test, benchmark, and compiler error verified locally on **Go 1.27.4**.

## Summary of Decisions
- **Scope:** 3 tracks, 20 chapters, 64 lessons (`20 concept`, `38 task`, `5 build`, `1 troubleshoot`), remapping all 24 legacy entries (`lesson-01`..`lesson-24`) with 9 direct-slug matches and zero collisions.
- **Running example:** **Corner Café** (matching `python`, `rust`, `angular`, `redis`, `algorithms`, `postgresql`, `docker`, `kafka`). Prices use integer cents (`int`) to keep money exact.
- **Go target:** **Go 1.27.4** (`windows/amd64`), covering Go 1.22 `for range` loop-variable scoping & `ServeMux` routing, Go 1.23 `iter`, Go 1.24 `omitzero`, `os.Root`, `b.Loop()`, `t.Context()`, Go 1.25 `sync.WaitGroup.Go` & `testing/synctest`, Go 1.26 `new(expr)` & `errors.AsType`, and Go 1.27 generic methods on concrete types, `uuid`, and `encoding/json/v2` notes.
- **Note on `-race` on this Windows host:** `gcc` (CGO) is not installed on the authoring machine (`go: -race requires cgo`), so concurrent tests run with `go test` and documented `-race` output cites `go.dev/doc/articles/race_detector` rather than inventing machine-specific addresses.
- **Worktree:** Sibling worktree `golang-revamp` on branch `revamp/topics` from `origin/main` (`6c80874`), keeping `golang/` untouched until publish.

## Execution Gates
- **Step 0–1:** Portable Go 1.27.4 toolchain, worktree `golang-revamp`, `revamp/DIAGNOSIS.md`, `revamp/PLAN.md`, `revamp/OUTLINE.md`, `prompts/golang-authoring-prompt.md`, `course.json`, `content/topics.json`, `content/legacy.json`.
- **Step 2:** Track 1 (Chapters 1–7, 24 lessons incl. 3 Corner Café projects), committed per chapter; verify 0 readability notes and 0 glossary forward-use notes.
- **Step 3:** Track 2 (Chapters 8–15, 26 lessons incl. 1 Corner Café project), committed per chapter.
- **Step 4:** Track 3 (Chapters 16–20, 14 lessons incl. 1 `troubleshoot` lesson + `database/sql` + Corner Café Health Checker capstone), committed per chapter.
- **Step 5:** Finalize `README.md`, `content/glossary.json`, balanced `quiz/questions.json`, run `validate --strict` + self-audit + `course-shell` build, report results and portal card snippet before merging/publishing.
