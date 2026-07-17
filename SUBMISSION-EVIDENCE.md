# Submission Evidence

This is the compact evidence bundle for the competition write-up. It lists claims the submission can safely make from this repository, with the artifact or command that supports each claim.

## Safe headline

Commonplace Epistack is a three-case demonstration of a self-improving epistemic methodology: source snapshots, typed ingests, casebook contracts, validators, quote verification, review/conformance records, and backlog outcomes turn lessons from casework into artifacts that future agents and maintainers can inspect and act on.

## Current repo facts

| Claim | Evidence |
|---|---|
| Three casebooks exist, one per competition case. | Root notes in `kb/lhc/notes/`, `kb/eggs/notes/`, and `kb/covid/notes/`. |
| The rebuild produced 26 source snapshots and 26 ingests. | [kb/work/rebuild-from-scratch/README.md](kb/work/rebuild-from-scratch/README.md). |
| The rebuild produced 14 casebook notes. | Same rebuild README; case note counts are LHC 6, eggs 4, COVID 4. |
| All six case collections validate with zero failures after `commonplace-init`. | Run the six `commonplace-validate` commands in [SUBMISSION-RUNBOOK.md](SUBMISSION-RUNBOOK.md). |
| All `verbatim` quotes in the casebook notes resolve against cited source snapshots. | `commonplace-verify-quotes kb/lhc/notes kb/eggs/notes kb/covid/notes` -> `127 match, 0 mismatch, 0 unresolved`. |
| The method is stance-neutral rather than verdict-producing. | Each case `notes/COLLECTION.md` requires source-grounding, describe-don't-adjudicate, and calibrated hedging. |
| The source layer is typed for casework-specific needs. | `kb/lhc/sources/types/epistack-snapshot.md` and `kb/lhc/sources/types/epistack-ingest-report.md`. |
| The workflow generated upstream methodology changes rather than only local prose. | [backlog-to-commonplace.md](backlog-to-commonplace.md). |
| Collection-conformance review and freshness were demonstrated during rebuild. | [kb/work/rebuild-from-scratch/README.md](kb/work/rebuild-from-scratch/README.md); durable summary only, runtime store not tracked. |

## Criteria Pointers

| Competition criterion | Repo evidence |
|---|---|
| Epistemic uplift | Casebook root notes make evidence, contested joints, and gaps explicit; quote checks make source links auditable. |
| Generalizability | LHC, eggs, and COVID stress different case shapes without changing the core casebook contract. |
| Compounding/shareability | Artifacts are structured markdown with local types, collection contracts, and deterministic checks. |
| Scalability | Additional contributors can add sources/notes and rerun validators/quote checks; semantic review remains bounded by oracle quality. |
| Methodological transparency | Rebuild plan, case contracts, local types, and backlog outcomes expose design choices and tradeoffs. |
| Adversarial robustness | The repo separates source capture from analysis, forces attribution, verifies quotes, and refuses in-repo truth verdicts. |
| Insight contribution | The object that improves is the methodology, not a single answer: casework failures become retained conventions, types, checks, or backlog items. |

## Non-Claims

- Do not claim the casebooks settle the controversies.
- Do not claim semantic review proves truth or grounding.
- Do not claim the review/freshness SQLite store is a portable tracked artifact; cite the rebuild record unless packaging runtime state separately.
- Do not claim clean-room independent replication has been run.
- Do not claim span-level source locators are fully solved; the current system combines typed capture fidelity, citation convention, and quote verification.
