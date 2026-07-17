# Submission Runbook

This file is the judge-facing path through the repository. It is meant to be runnable and inspectable rather than comprehensive.

## 1. Setup

This repository consumes the Commonplace framework from the sibling checkout `../commonplace`. **Pin that checkout to tag `v0.1.3`** — main moves quickly (600+ commits since the last tagged release, including a same-day cluster restructuring), and this submission's evidence was produced against 0.1.3, not against whatever main happens to be when you clone it:

```bash
git clone https://github.com/zby/commonplace ../commonplace
cd ../commonplace && git checkout v0.1.3
uv venv && uv pip install -e .
cd -
```

Make sure that venv's `bin/` is on `PATH` in the shell you run the commands below from (`. ../commonplace/.venv/bin/activate`, or set up direnv per `../commonplace/INSTALL.md`).

The generated framework surface is intentionally gitignored here, so a fresh checkout may need initialization before validation works.

Check tooling:

```bash
command -v commonplace-validate
command -v commonplace-verify-quotes
```

If `kb/types/` or `kb/commonplace/` is missing, regenerate the local Commonplace scaffold:

```bash
commonplace-init
```

This creates ignored runtime/scaffold files such as `kb/types/`, `kb/commonplace/`, `.agents/skills/`, and `.claude/skills/`.

## 2. Deterministic Checks

Validate the six case collections:

```bash
commonplace-validate kb/lhc/sources
commonplace-validate kb/lhc/notes
commonplace-validate kb/eggs/sources
commonplace-validate kb/eggs/notes
commonplace-validate kb/covid/sources
commonplace-validate kb/covid/notes
```

Expected current result: all six commands exit 0 with no warnings or failures. Source collections may print orphan `INFO` lines for ingest reports; those are informational, not warnings or failures.

Verify every casebook `verbatim` quote against its cited source snapshot:

```bash
commonplace-verify-quotes kb/lhc/notes kb/eggs/notes kb/covid/notes
```

Expected current output:

```text
Checked 14 Markdown files: 127 match, 0 mismatch, 0 unresolved.
```

## 3. Casebook Walkthrough

Start with the three root notes:

- LHC: [kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md](kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md)
- Eggs: [kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md](kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md)
- COVID: [kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md](kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md)

Each casebook note should let a reader move from a claim to the source layer:

1. Open a root note.
2. Follow a linked contested joint or dependency note.
3. Follow its cited source snapshot or ingest report.
4. Check whether the note marks a claim as `verbatim`, paraphrase-layer, second-hand, synthesis, or inference.
5. Re-run validation or quote verification after any edit.

The LHC case is the cleanest first walkthrough because its structure is a dependency chain: cosmic-ray comparison, stable dense-star bounds, Plaga's metastable objection, the Giddings-Mangano reply, legal/public objections, and the strangelet side branch.

## 4. Methodology Evidence

The rebuild record is [kb/work/rebuild-from-scratch/README.md](kb/work/rebuild-from-scratch/README.md). It records:

- 26 typed source snapshots and ingests.
- 14 rebuilt casebook notes.
- `commonplace-validate` on all six case collections: 0 failures.
- `commonplace-verify-quotes`: 127 match, 0 mismatch, 0 unresolved.
- Collection-conformance review: 14/14 PASS after WARN fixes.
- Freshness demonstration: a note edit made a review baseline stale.

The case contracts are part of the method:

- [kb/lhc/notes/COLLECTION.md](kb/lhc/notes/COLLECTION.md)
- [kb/eggs/notes/COLLECTION.md](kb/eggs/notes/COLLECTION.md)
- [kb/covid/notes/COLLECTION.md](kb/covid/notes/COLLECTION.md)

The project-local source types are here:

- [kb/lhc/sources/types/epistack-snapshot.md](kb/lhc/sources/types/epistack-snapshot.md)
- [kb/lhc/sources/types/epistack-ingest-report.md](kb/lhc/sources/types/epistack-ingest-report.md)

Framework gaps and outcomes are tracked in [backlog-to-commonplace.md](backlog-to-commonplace.md). This is the bridge from casework back into the Commonplace improvement loop.

## 5. Judging Criteria Map

| Criterion | Where to inspect |
|---|---|
| Epistemic uplift | Root notes and contested-joint notes expose load-bearing evidence, gaps, and uncertainty without collapsing the controversy into a verdict. |
| Generalizability | Three different case shapes: technical risk chain, nutrition-guideline dispute, and institutionally contested pandemic-origin case. |
| Compounding and shareability | Source snapshots, ingests, casebook notes, collection contracts, local types, validation commands, and backlog outcomes are structured artifacts other agents can extend. |
| Scalability | More sources and contributors add more snapshots, notes, review jobs, and quote checks; stronger models can widen search and review reach while deterministic checks remain fixed. |
| Methodological transparency | Case contracts, rebuild plan, local source types, and backlog outcomes explain why the workflow is shaped this way. |
| Adversarial robustness | The repository separates source capture from analysis, requires attribution, verifies verbatim quotes, and refuses in-repo truth adjudication. |
| Insight contribution | The submission treats epistemic methodology itself as the self-improving object: failures become retained rules, gates, or backlog items that affect the next run. |

## 6. Limits

- The casebooks are stance-neutral maps, not final adjudications.
- Semantic conformance review is fallible. The documented PASS sweep is evidence of review discipline, not proof of truth.
- The review/freshness store is runtime state; the durable record is the rebuild README and the retained artifacts.
- Span-level source locators remain a local convention plus quote verification, not a fully typed source-span system.
- Clean-room independent replication is designed in the framework-side submission work, but this repository's evidence is the completed rebuild and its audits.
