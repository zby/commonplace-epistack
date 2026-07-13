# Workshop: rebuild casebooks from scratch

Status: **complete** (2026-07-13) — Phases 0–5 done; conformance demonstrations shipped from **this repo**.

> **Canonical source:** `../commonplace/kb/work/epistack-examples-rebuild/` in the framework repo. Sync [plan.md](./plan.md) from `epistack-rebuild-plan.md` when the framework plan changes. Edit the copy here during execution; promote durable findings via `backlog-to-commonplace.md`.

## Where work happens

All rebuild execution — init, migration, note authoring, validation, review, commits — happens **in this repository** (`epistack-casebooks`), not from the Commonplace framework checkout.

Open this repo as the workspace so `direnv` loads the local venv and `commonplace-*` commands resolve against the editable-installed package:

```bash
cd /path/to/epistack-casebooks
direnv allow    # once per machine
command -v commonplace-validate
command -v commonplace-verify-quotes
```

Read [plan.md](./plan.md) for phase procedures. This README tracks progress and session handoff.

## Goal

Produce conformance demonstrations for LHC, COVID, and eggs that:

- carry `genre` on every snapshot and no `source_type` on ingest reports (ADR 045)
- pass `commonplace-validate` with zero failures on all six case collections
- pass `commonplace-verify-quotes` with zero mismatches on all casebook notes (ADR 046)
- satisfy collection-conformance review against each case's `notes/COLLECTION.md` (ADR 041)
- demonstrate review freshness on the general store (ADR 052)
- carry no global `status` field and no inferred `user-verified: true` (ADR 044)

## Progress

| Phase | Status | Commit / notes |
|---|---|---|
| 0 — init surface | **done** | `0a1f1cc` — `commonplace-init`; synced `kb/sources/types/` from framework |
| 1 — archive downstream | **done** | `3bd4b4d` — deleted 14 notes, 26 ingests, review artifacts; kept sources |
| 2 — source migration | **done** | `2b8cf1f` — 26 snapshots + 26 ingests; validate 0 failures |
| 2.0 — local source types | **done** | 2026-07-13 — `epistack-snapshot` / `epistack-ingest-report` at `kb/lhc/sources/types/`; capture fidelity typed; 0 genre warnings |
| 3 — casebook rebuild | **done** | 14 notes (6 LHC, 4 eggs, 4 COVID); validate 0 failures; verify-quotes 116 match / 0 mismatch |
| 4 — corpus verification + freshness | **done** | 14 collection-conformance baselines; staleness demo on `lsag-cosmic-ray-argument` edit |
| 5 — backlog + close workshops | **done** | Outcomes appended; `post-commonplace-upgrade` retired |

### Collection-conformance sweep (2026-07-13, codex partition)

| Case | PASS | WARN | FAIL |
|---|---:|---:|---:|
| LHC (6) | 3 | 3 | 0 |
| eggs (4) | 1 | 3 | 0 |
| COVID (4) | 3 | 1 | 0 |

Old first-build calibration: 14/14 WARN on neutrality gate. Rebuild: 7/14 PASS, 7/14 WARN, 0 FAIL — v2 `## Review` anti-rationalisation wording holds; remaining WARNs are synthesis glosses and grade-mixing (LHC strangelet note).

### Freshness demonstration

- Store: `kb/reports/commonplace-store.sqlite` (14 `review-pair` baselines)
- Before edit: `commonplace-freshness-status --json` exit 0 (fresh)
- Edit: `kb/lhc/notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md` (reverted after demo)
- Staleness surfaced by: `commonplace-review-target-selector` (`note-changed`) and `commonplace-freshness-status` (exit 1, 1 stale target)

## Key inputs (in this repo)

| Input | Role |
|---|---|
| [plan.md](./plan.md) | Execution authority — phases, gates, closure criteria |
| `kb/work/post-commonplace-upgrade/track-b/source-type-inventory.md` | Genre decisions used in Phase 2 |
| Each case `notes/COLLECTION.md` | Frozen dialectical contract |
| `kb/commonplace/reference/adr/045-*.md`, `046-*.md`, `052-*.md` | Shipped constraints (read-only mirror) |
| `backlog-to-commonplace.md` | Framework gap log — append Outcomes in Phase 5 |

## Evaluation boundary

- **Do not edit `kb/commonplace/`** — read-only mirror.
- **Do not adjudicate** the three controversies.
- **Do not repair old notes in place** — git history retains the first build (`3bd4b4d^`).
- **Do not reopen** `kb/work/post-commonplace-upgrade/track-a/factorial/`.
- Log framework gaps in `backlog-to-commonplace.md`; do not edit `../commonplace` directly.

## What closes this workshop

See [plan.md § What closes this workshop](./plan.md#what-closes-this-workshop). Then retire `post-commonplace-upgrade`, update `AGENTS.md`, and delete or pointer-stub this directory.