# Workshop: rebuild casebooks from scratch

Status: **Phase 3 ready** (2026-07-13) — Phases 0–2 committed; casebook rebuild runs from **this repo**.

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
| 3 — casebook rebuild | **next** | LHC → eggs → COVID; per-note validate + verify-quotes |
| 4 — corpus verification + freshness | pending | |
| 5 — backlog + close workshops | pending | |

### Phase 3 checklist (LHC first)

Coverage anchors from [plan.md](./plan.md); first-build filenames in git parent `3bd4b4d^` are a coverage checklist only.

- [ ] Root: `whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md`
- [ ] `lsag-cosmic-ray-argument-and-its-dependency-chain.md`
- [ ] `plaga-giddings-mangano-metastable-black-hole-dispute.md`
- [ ] `whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md`
- [ ] `wagner-sancho-lawsuit-objections-and-court-disposition.md`
- [ ] `ord-hillerbrand-sandberg-argument-reliability-critique.md`

After each note: `commonplace-validate <note>` and `commonplace-verify-quotes <note>` (target zero mismatches). After LHC case: collection-conformance review + finalize jobs.

### WIP from cross-repo session

A draft LHC root note may exist uncommitted from work started outside this repo. **Discard or recommit from an in-repo session** — do not treat it as authoritative until validated in this environment.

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