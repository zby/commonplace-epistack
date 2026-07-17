# Commonplace Epistack

Agent-operated epistemic casebooks for the FLF Epistemic Case Study Competition.

This repository demonstrates a Commonplace-based workflow for turning messy public controversies into source-grounded, reviewable casebooks. The casebooks map what is claimed, who claims it, what depends on what, and where the contested joints and gaps are. They do **not** adjudicate which contested position is true.

## What is here

| Case | Entry point | Shape |
|---|---|---|
| LHC black-hole risk | [kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md](kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md) | Technical dependency chain plus critic/reply structure |
| Egg/cholesterol nutrition | [kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md](kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md) | Conflicting epidemiology, guideline reversal, subgroup dispute |
| COVID-19 origins | [kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md](kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md) | Institutional disagreement, market-origin evidence, genomic-feature dispute |

Current built surface:

- 26 source snapshots and 26 ingest reports.
- 14 casebook notes: LHC 6, eggs 4, COVID 4.
- Project-local source types for `genre`, `capture_fidelity`, and `authoritative_artifact`.
- A rebuild record with validation, quote-verification, collection-conformance, and freshness evidence in [kb/work/rebuild-from-scratch/README.md](kb/work/rebuild-from-scratch/README.md).

## Run it

Start with [SUBMISSION-RUNBOOK.md](SUBMISSION-RUNBOOK.md). It gives the setup, validation commands, expected outputs, and a short walkthrough for judges.

The important audit command is:

```bash
commonplace-verify-quotes kb/lhc/notes kb/eggs/notes kb/covid/notes
```

Expected current output:

```text
Checked 14 Markdown files: 127 match, 0 mismatch, 0 unresolved.
```

## Method in one paragraph

The submission is not a claim that Commonplace has solved epistemic assessment. It is a claim about a self-improving epistemic methodology: source capture, casebook contracts, type checks, quote verification, semantic review, backlog outcomes, and retained design rationale form a loop where discovered failures can become operative changes to the next run. Mechanical checks run unattended where the oracle is strong; human judgment remains at gates whose semantic oracle is not yet strong enough.

## Non-claims

- The casebooks do not pronounce verdicts on LHC safety, egg health effects, or COVID origins.
- Semantic review is not treated as proof; it is a fallible gate that needs calibration.
- Generalization is demonstrated by three worked case shapes and bounded by the documented rebuild, not proven by a clean-room independent replication.
