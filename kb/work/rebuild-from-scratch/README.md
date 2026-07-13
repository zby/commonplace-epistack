# Workshop: rebuild casebooks from scratch

Status: **complete** (2026-07-13)

> **Canonical source:** `../commonplace/kb/work/epistack-examples-rebuild/epistack-rebuild-plan.md` in the framework repo. [plan.md](./plan.md) is the execution copy. Durable findings in `backlog-to-commonplace.md`.

## Outcome

From-scratch rebuild of all three FLF casebook demonstrations on the current Commonplace surface (ADR 045/046/052). Sources retained; downstream artifacts rewritten.

| Gate | Result |
|---|---|
| `commonplace-validate` (6 collections) | **0 failures** |
| `commonplace-verify-quotes` (14 notes) | **127 match, 0 mismatch, 0 unresolved** |
| Collection-conformance (`grok-4`) | **14/14 PASS** (final sweep after WARN fixes) |
| Ingest `Connections Found` | **26/26** refreshed — no empty-collection prose |
| Review freshness (ADR 052 v1) | **14 baselines** in `commonplace-store.sqlite`; edit on `lsag-cosmic-ray-argument` → selector `note-changed` + `commonplace-freshness-status` exit `stale` |

**Commits:** source layer `a1e0af8`; Phase 3 notes `dd50d4b`; Phase 4–5 closeout (this session).

## Casebook entry points

| Case | Root note | Notes |
|---|---|---|
| LHC | [whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md](../../lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md) | 6 |
| Eggs | [whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md](../../eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md) | 4 |
| COVID | [whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md](../../covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md) | 4 |

## Conformance sweep (documented)

First pass (pre-WARN fixes): 7 PASS / 7 WARN / 0 FAIL — improved from first build's 14/14 WARN. WARNs were uncited evaluative glosses in synthesis sections; fixed by labelling `*(This note's own …)*` blocks, correcting grounding-layer markers, and segregating grade-mixed material. Final requested re-sweep: **14/14 PASS**.

## Freshness demonstration

Target: `kb/lhc/notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md` :: `collection/lhc/notes` (`grok-4` partition).

1. Before edit: `commonplace-freshness-status --json` → `exit_class: fresh`, 0 stale targets; selector → 0 stale pairs.
2. Deliberate edit to dependency-map label → selector reports `note-changed`; `commonplace-freshness-status --json` → `exit_class: stale`, 1 `review-pair` target with `input-changed` on note role.
3. Edit reverted before commit; re-run collection-conformance to refresh baseline if needed.

ADR 052 v1 does **not** implement `collection-maintenance` membership staleness — ingest↔casebook alignment remains authoring discipline.

## Progress log

| Phase | Status | Notes |
|---|---|---|
| 0 | done | `0a1f1cc` |
| 1 | done | `3bd4b4d` |
| 2 | done | `2b8cf1f` |
| 2.0 | done | `a1e0af8` — local source types |
| 3 | done | `dd50d4b` — 14 notes + ingest refresh |
| 4 | done | validate/quotes/conformance/freshness |
| 5 | done | backlog outcomes, `post-commonplace-upgrade` archived, `AGENTS.md` updated |

## Key inputs (historical)

| Input | Role |
|---|---|
| [plan.md](./plan.md) | Full phase procedures |
| `kb/work/post-commonplace-upgrade/track-b/source-type-inventory.md` | Genre decisions (Phase 2) |
| Each case `notes/COLLECTION.md` | Frozen dialectical contract |
| `kb/lhc/sources/types/` | Project-local snapshot/ingest types |
| `backlog-to-commonplace.md` | Framework gap channel + Outcomes |