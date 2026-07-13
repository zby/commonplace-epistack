# Workshop: rebuild casebooks from scratch

Status: **in progress** — Phases 0–3 complete; **Phase 4 in progress** (2026-07-13)

> **Canonical source:** `../commonplace/kb/work/epistack-examples-rebuild/epistack-rebuild-plan.md` in the framework repo. [plan.md](./plan.md) is the execution copy; sync from framework when the plan changes. Promote durable findings via `backlog-to-commonplace.md`.

## Agent handoff — start here

Open **this repo** (`epistack-casebooks`) as the workspace. Confirm tooling:

```bash
direnv allow    # once per machine
command -v commonplace-validate
command -v commonplace-verify-quotes
command -v commonplace-freshness-status
```

**Do not re-run Phases 0–2.0** unless something is broken. The source layer is done and committed (`a1e0af8`).

### What is already done

| Phase | Status | Evidence |
|---|---|---|
| 0 — init surface | **done** | `commonplace-init`; ADR 045/046/052 commands resolve |
| 1 — archive downstream | **done** | `3bd4b4d` — first-build notes/ingests cleared; sources retained |
| 2 — source `genre` migration | **done** | `2b8cf1f` — 26 snapshots + ingests |
| 2.0 — local source types | **done** | `a1e0af8` — `kb/lhc/sources/types/{epistack-snapshot,epistack-ingest-report}`; typed `capture_fidelity` / `authoritative_artifact`; 0 genre warnings |

### What you should do next (Phase 3)

Read [plan.md § Phase 3](./plan.md#phase-3--casebook-rebuild). Order: **LHC → eggs → COVID**.

1. Each `kb/{case}/notes/` holds **only `COLLECTION.md`** — no casebook notes yet (interrupted rebuild cleared 2026-07-13).
2. All 26 ingests use **empty-casebook placeholders** in `Connections Found` — refresh each case's ingests after that case's notes are written (name durable roles; link live notes; never claim the collection is empty once notes exist).
3. **No review artifacts** — `kb/reports/commonplace-store.sqlite` and `kb/reports/review-jobs/` were removed; create fresh on first Phase 4 review run.
4. Use **git history** as a coverage checklist, not a template: `git show '3bd4b4d^:kb/lhc/notes/'` (and eggs/covid) lists first-build note slugs.

Per-note gates while writing:

```bash
commonplace-validate kb/lhc/notes/<file>.md
commonplace-verify-quotes kb/lhc/notes/<file>.md
```

After each case: refresh that case's ingest `Connections Found` sections, then collection-conformance review on all notes in the case.

### Source-layer contracts (do not regress)

- Snapshots: `type: …/epistack-snapshot.md` with `genre`, `capture_fidelity`, `authoritative_artifact` where applicable — see `kb/lhc/sources/types/epistack-snapshot.md`.
- Ingests: `type: …/epistack-ingest-report.md`; no `source_type`; COVID cluster carries typed `standing` blocks per `kb/covid/sources/COLLECTION.md`.
- Types menu: each case `sources/COLLECTION.md` points at `kb/lhc/sources/types/` (tracked, not gitignored `kb/sources/types/`).

### Local types beyond Phase 2.0

Phase 2.0 typed the **source layer** only. [plan.md § Local types roadmap](./plan.md#local-types-roadmap) lists watch triggers for Phase 3+: optional `casebook-claim` note type, `standing` on LHC/eggs institutional ingests, per-genre lens docs. Default remains plain `note` + `COLLECTION.md` until mechanical failures justify a new type.

### Coverage anchors (from plan)

**LHC (~6 notes + root):** safety-dispute map; LSAG cosmic-ray chain; Plaga/G&M dispute; strangelet branch; micro black-hole branch; Wagner/Sancho lawsuit; Ord–Hillerbrand–Sandberg critique.

**Eggs (~4 notes + root):** dietary cholesterol map; 2015 guideline reversal; Zhong vs null meta-analyses; diabetic subgroup.

**COVID (~4 notes + root):** zoonosis vs lab-incident map; official assessments; Huanan market joint; furin/genomic joint; cite `standing.independence` on zoonotic paper cluster.

### Closure bar (Phases 3–5)

See [plan.md § What closes this workshop](./plan.md#what-closes-this-workshop). Summary:

1. Zero `commonplace-validate` failures on all six case collections.
2. Zero `commonplace-verify-quotes` mismatches.
3. Collection-conformance sweep documented.
4. Review freshness on `commonplace-store.sqlite` demonstrated.
5. Backlog Outcomes appended; `post-commonplace-upgrade` retired; update `AGENTS.md`.

## Progress log

| Phase | Status | Commit / notes |
|---|---|---|
| 0 | done | `0a1f1cc` |
| 1 | done | `3bd4b4d` |
| 2 | done | `2b8cf1f` |
| 2.0 | done | `a1e0af8` |
| 3 | **done** | 14 notes (6 LHC + 4 eggs + 4 COVID); 124/124 quote matches; ingests refreshed |
| 4 | **in progress** | collection-conformance: 7 PASS / 7 WARN (first pass); freshness store created |
| 5 | pending | |

## Evaluation boundary

- **Do not edit `kb/commonplace/`** — read-only mirror.
- **Do not adjudicate** the three controversies.
- **Do not repair old notes in place** — first build at `3bd4b4d^`; interrupted Phase 3 drafts were deleted, not committed.
- **Do not reopen** `kb/work/post-commonplace-upgrade/track-a/factorial/`.
- Log framework gaps in `backlog-to-commonplace.md`.

## Key inputs

| Input | Role |
|---|---|
| [plan.md](./plan.md) | Full phase procedures and gates |
| `kb/work/post-commonplace-upgrade/track-b/source-type-inventory.md` | Genre decisions (already applied in Phase 2) |
| Each case `notes/COLLECTION.md` | Frozen dialectical contract |
| `kb/lhc/sources/types/` | Project-local snapshot/ingest types |
| `backlog-to-commonplace.md` | Framework gap channel |