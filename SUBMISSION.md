# Commonplace Epistack — FLF Epistemic Case Study Competition submission

**Repos:** this repository (casework: three casebooks, evidence, judge runbook) and [`commonplace`](https://github.com/zby/commonplace) (framework: methodology, types, validators, review system) — pinned at tag [**`v0.1.3`**](https://github.com/zby/commonplace/tree/v0.1.3), not a moving main. See `SUBMISSION-RUNBOOK.md` for setup and the audit commands.

**What this is, precisely.** Commonplace is our general methodology for agent-operated, typed, review-gated knowledge bases. Epistack is that methodology *applied* to private epistemology — one investigator building a trustworthy, structured view of a contested topic for themselves — not a separate methodology invented for this competition. What follows demonstrates the application on real material; it is not yet a self-contained package someone else could point at a new topic today (Section 7 names this limit directly).

---

## 1. Why compounding fails under agents, and what we did about it

Investigations compound only when the next investigator — human or agent — can recover *why* the working knowledge base looks the way it does, and can trust that what it says is still true. In practice this fails in three ways that read as separate problems but are one failure: rationale nobody rereads, indexes that claim completeness they don't have, and conventions that drift silently from the code meant to enforce them. Each cuts the same path — from a retained rule to the next agent that should have obeyed it.

In an agent-operated system this is sharper than in a human-only one, because the methodology is not documentation *about* the system — it is the system's operative rule. An agent reads the collection contract, the type spec, the review criterion, and derives its behavior from what it found, with nobody deciding to re-derive it by hand. That means the unglamorous parts — descriptions written as retrieval filters, completeness marks that are enforced rather than merely asserted, quote verification that fails a build rather than warns — are epistemic infrastructure, not housekeeping. A rule nobody can find is inert; a completeness claim that stops a thorough reader while members are still missing cuts the wire exactly where it is trusted.

**What we built in response** is not a claim that we solved epistemic assessment. It is a demonstration that Commonplace's self-improving loop — source capture, casebook contracts, type checks, quote verification, semantic review, and a backlog channel — carries over to private epistemology intact: discovered failures become operative changes to the next run, not lessons that evaporate. Section 7 reports a real failure this loop caught in its own evaluation layer — we are not asserting this abstractly.

## 2. The loop, and where the human is

The methodology is a **proposal-selection improvement loop**: a candidate change is generated (search), evaluated with a real chance of rejection (evaluation), and — if accepted — preserved with authority over a consumer, not merely filed (operative retention).

```
search      — a candidate change enters consideration
  → evaluation   — grounds to accept or reject, under an objective it could fail
  → operative retention — the accepted change is preserved with authority over
                          a consumer, not merely filed
  → changed conditions for the next pass — reached via retrieval, not memory
```

Three things a judge should take from this and nothing more:

1. **Operative is the load-bearing word.** A reviewed note nothing loads has no consumer; a patch never merged has no channel; a validator nothing invokes has no force. In each case the work happened and the loop stayed open, not closed.
2. **Search reach and evaluation strength are independent limits.** Evaluation cannot select a candidate that search never reaches, and a stronger evaluator does not widen what search considers.
3. **Acceptance is an improvement *claim*, not improvement.** The oracle certifies that a candidate met the criterion applied — not that the system got better. The criterion can be wrong, partial, or measuring the wrong thing.

**Where the human sits, and where it doesn't.** We do not claim this loop is uniformly autonomous, and we do not claim it is uniformly human-run either — both are false, and the honest answer is that it splits by pathway. Some pathways are machine- or agent-mediated end to end: `commonplace-verify-quotes` checking a citation against its snapshot, `commonplace-validate` enforcing a type contract, the collection-conformance selector deriving what needs re-review after an edit. These run unattended and are exactly as trustworthy as the check behind them. Other pathways stay with a person: noticing that a case needs a new contested-joint note, judging that a synthesis correctly represents a dispute rather than flattening it. The methodology's contribution is not eliminating the human — it's making it legible *which* gates are still human and *why*, and giving a concrete procedure (Section 7) for moving a gate from the human side to the machine side one step at a time, without ever pretending the move has already happened.

## 3. Design rationale management

Retaining a decision's *why* — not just its *what* — is established practice (design rationale management; IDEF9/IDEF6), and this submission's contribution is not the idea but a concrete distribution of it across surfaces that agents actually read:

| Rationale state | Surface | Role in the loop |
|---|---|---|
| Active exploration | Workshops | Candidate changes not yet earned |
| Finished but undecided | Design proposals | Options, forces, free choices named |
| Implemented decision | Architecture decision records (ADRs) | Committed changes and their consequences |
| Local contract | Per-collection conventions (`COLLECTION.md`) | Problem-local bounds without a universal claim |
| Shared machinery | Types, validators, package code | Promoted only after scope and enforcement are clear |
| Rejected or displaced | Backlog outcomes | Why an alternative was **not** selected |

That last row is not decoration. This repository's casework is a **consumer** of the framework, never a co-author of it — `kb/commonplace/` here is a read-only mirror, edited only upstream. When casework surfaced a real framework gap, the rule was: build it local-first, prove it on real case material, then log the ask in [`backlog-to-commonplace.md`](backlog-to-commonplace.md) rather than editing upstream directly. That file is append-only and dated, with explicit **Adopted / Partly adopted / Open / Superseded** outcomes — an auditable trail from casework friction to (or not to) an upstream change, which is the compounding claim made checkable rather than asserted.

## 4. The stack, layer by layer, with its oracles

| Layer | What bounds the design | Oracle today | Autonomy |
|---|---|---|---|
| **Ingestion** | Capture bounds citation; provenance without an in-repo ranking of sources | **Hard** — every `verbatim` quotation is checked against its cited snapshot exactly | Unattended, warranted |
| **Structure** | The contested substance cannot flatten; a stance scalar on a claim node is prohibited by contract | **Mixed** — schema and collection contracts are mechanical; whether a synthesis correctly represents a dispute is judgment | Partial |
| **Assessment** | Shared ground gets a mechanical check; local judgment gets a documented, reviewed criterion | **Soft, and honestly so** — semantic criteria are fallible, and Section 7 reports one that was demonstrably inert before it was caught | Human stays at the gate |

The last column is the point, not an embarrassment: the methodology does not claim the assessment gate is solved. It claims to know *which* gate is unwarranted, *why*, and what would warrant it — and it keeps a human there until that's true.

**The artifact grammar that makes the table checkable, not just asserted.** Every casebook artifact declares a `type` — a path to a type spec fixing its required frontmatter and sections — so a note claiming to be a structured argument but missing its reasoning section fails validation rather than passing silently. Every source resolves to a **retained snapshot** (capture method, capture date, genre), not a live URL that can rot or edit under you — a citation cannot assert more fidelity than its capture preserved. Every relationship link carries a label naming a reader's need (`grounds`, `contradicts`, `contrasts`, `exemplifies`) and must pass the test *"[source] connects to [target] because [specific reason]"* — a relationship that can't complete that sentence isn't a link. And two rules are enforced by keeping them **out** of the schema: no stance scalar on a claim node (support and rebuttal live on attributed edges, never as `polarity:` or `confidence:` frontmatter), and no stored confidence cache anywhere, because a credence that isn't recomputable from ground truth is a stale-trusted-cache trap — it drifts from the prose that earned it and gets believed anyway.

## 5. Reference implementation

All figures below are independently reproducible from this repository at tag `v0.1.3` of the framework (`SUBMISSION-RUNBOOK.md` gives the exact commands):

- **Three casebooks, one per competition case**, not a single worked example generalized by assertion: `kb/lhc/notes/` (6 notes), `kb/eggs/notes/` (4 notes), `kb/covid/notes/` (4 notes) — 14 casebook notes total, over 26 source snapshots and 26 ingest reports across genres (peer-reviewed papers, a federal court filing, intelligence-community assessments, a WHO joint report, dietary guideline documents, a conference-safety review).
- **Structural conformance**: `commonplace-validate` on all six case collections (three cases × sources/notes) — **0 failures.**
- **Referential conformance**: `commonplace-verify-quotes` across all 14 notes — **127 match, 0 mismatch, 0 unresolved.** This is the one-command adversarial demo in the Appendix: break a quotation, watch it fail; undo it, watch it pass.
- **Semantic conformance**: a collection-conformance review pass reached **14/14 PASS** — but only after a first sweep found real issues (uncited evaluative glosses in synthesis prose, mis-marked grounding layers) and they were fixed, not glossed over. `commonplace-freshness-status` currently reports this review state as **fresh** — nothing has drifted since.
- **Freshness demonstrated live, not just claimed**: editing a dependency-map label in the LHC cosmic-ray note flips its target from `fresh` to `stale` with a diff a reviewer can inspect; reverting flips it back. Staleness is computed from snapshot comparison, not remembered from git history.

## 6. Three stress tests

The same pipeline — capture, connect, structure, verify, review — ran on three cases chosen for genuinely different challenge shapes. None of the three casebooks adjudicates its controversy; each maps who claims what, on what basis, and where the claims contest each other.

**LHC — a single load-bearing dependency chain, with its weakest joints kept visible.** The root note, [`whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md`](kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md), sits over five companion notes mapping a real argument structure: [the LSAG cosmic-ray argument and its dependency chain](kb/lhc/notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md) (nature has already run ~10⁵ LHC-equivalent programmes; the report's own quantitative claims, verbatim, with the velocity/capture limitation both proponents and objectors flag, and the dense-body repair built for it); [the Plaga/Giddings-Mangano dispute](kb/lhc/notes/plaga-giddings-mangano-metastable-black-hole-dispute.md) over a third scenario that one physicist argued evades the standard safety exclusion; [the Ord-Hillerbrand-Sandberg critique](kb/lhc/notes/ord-hillerbrand-sandberg-argument-reliability-critique.md), a standing methodological objection that safety reports estimate risk *conditional on the argument's own soundness*, attached as a `grounds`-level node one hop from the crux it threatens, not buried in a global caveat; and [the Wagner/Sancho lawsuit](kb/lhc/notes/wagner-sancho-lawsuit-objections-and-court-disposition.md), whose objections were disposed of on jurisdictional grounds, not on their scientific merits — a distinction the note keeps visible rather than treating "case dismissed" as "argument refuted." A reader can walk the densest dependency from "the LHC is safe" to the single most speculative assumption it rests on, in a few hops, sourced the whole way.

**COVID — parallel institutional and scientific disagreement that must not collapse into a false consensus.** The root note, [`whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md`](kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md), maps the zoonotic and lab-incident cases side by side without merging them into one pro/con list, and states directly in its own prose — sourced from each paper's own ingest metadata — that the three flagship zoonotic-origin papers (Andersen 2020, Worobey 2022, Pekar 2022) **share authors and, in one case, share underlying case data**, so treating six independent-sounding analyses as six independent data points would misstate the evidence. [The official-assessments note](kb/covid/notes/official-assessments-disagree-on-covid-origins.md) maps four institutional bodies — WHO-China 2021, the Bloom et al. critique of it, US ODNI (2021/2023), and WHO SAGO 2022 — that reach different, internally hedged or split postures on the same question, holding them apart rather than averaging them into a single "official view." [The furin-cleavage-site note](kb/covid/notes/furin-cleavage-site-and-genomic-features-contested-joint.md) and [the Huanan-market note](kb/covid/notes/huanan-market-epicenter-contested-joint.md) each map a single genomic or epidemiological joint where the two sides read the *same* evidence oppositely. Every claim above is a verbatim quotation checked against its snapshot, not a paraphrase we are asking you to trust.

**Eggs — mundane, open-ended, and a good test of whether stratification beats averaging.** The root note, [`whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md`](kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md), maps a case that splits across two evidence tiers (biomarker vs. hard clinical outcome) and runs through a guideline body publicly reversing part of its own prior position. [The 2015-reversal note](kb/eggs/notes/2015-dietary-guideline-cholesterol-reversal-and-its-limits.md) shows this was **three distinct institutional positions, not one clean reversal** — the DGAC's "not a nutrient of concern," the final 2015-2020 guidelines' narrower, more qualified language, and the AHA's separate two-tier position — each captured verbatim rather than harmonized into a single storyline. [The Zhong-vs-null note](kb/eggs/notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md) maps a direct meta-analysis dispute (Zhong 2019's positive dose-response finding against Rong 2013's and Drouin-Chartier 2020's null results, including the direct rebuttal), and [the diabetic-subgroup note](kb/eggs/notes/diabetic-subgroup-as-a-contested-joint.md) isolates the one place the null-overall meta-analyses still report an elevated signal — a genuine contested joint the casebook keeps visible rather than smoothing over "eggs are fine in moderation."

**What we are not claiming.** The correlated-evidence and funding-provenance mechanisms our assessment-layer thinking argues for (Section 7) are demonstrated here as **attributed prose sourced from ingest metadata** — the independence flag on the COVID zoonotic papers is real and quote-checked — not as a separately computed, generalized clustering artifact. That generalization is a named direction, not a shipped feature; overstating it would be exactly the kind of unearned confidence this methodology is built to refuse.

## 7. Where the oracles run out, and what we are building

**A caught failure, reported because it's the load-bearing result, not despite that.** During framework-side calibration work (not this repository's casebooks — the framework's own review criteria), a semantic conformance criterion was authored, shipped, and trusted for three days while its central limb had a **zero firing rate against known positives**. It was ruled MET in 12 of 12 blind reviews, including reviews of two notes known to have drifted, and produced articulate, plausible-sounding output throughout. Nothing readable in the twelve reviews distinguished the inert limb from a working one. The generalizable warning: **a fluent LLM judge is observationally identical to a working one, because the missing signal is exactly the signal the judge was supposed to supply** — and a stack cannot discover this by reading its own reviews. A four-note labelled sample (two drifted, two clean, three blind reviewers each) exposed the failure in one afternoon; the repaired criterion separated cleanly on that sample (3/3 and 3/3, in-sample, not a general detection-rate claim). A non-leaking, human-labelled regression suite that would catch a repeat automatically is **designed, not yet shipped** ([calibration proposal](https://github.com/zby/commonplace/blob/v0.1.3/kb/reference/proposals/calibrating-semantic-gates-against-labelled-fixtures.md)).

**What this repository's own conformance sweep does and doesn't tell you.** The 14/14 PASS reported in Section 5 is a *different*, already-repaired criterion, run against real casework, that went from 14/14 WARN on a first pass to 14/14 PASS after genuine fixes (uncited evaluative glosses, mis-marked grounding). It is not evidence against the finding above — it is evidence that the review discipline that caught the finding also functions normally when the criterion isn't broken. We report both because conflating "our gate passed" with "our gate is trustworthy" is exactly the false-settling the competition brief asks entrants to detect, including in themselves.

**Other named limits, not solved in prose:**

- **Not yet a self-contained package.** Standing up a new casebook today means a person familiar with Commonplace hand-assembling the collection contracts, local types, and case structure — the way these three were built — not running a tool against a new topic and getting a casebook out. Turning the application into a reusable package is future work, not a claim this submission makes.
- **No enforced lineage from proposal → ADR → implementation.** Design rationale management here is a *distributed-surfaces-plus-author-discipline* practice, not a mechanically-traced one; an unretrieved rule is still an inert rule even when it is retained somewhere.
- **Generalization is demonstrated on three worked case shapes, not proven by independent replication.** A clean-room convergence experiment that would separate forced structure from freely chosen structure is designed and preregistered, not run.
- **Correlated-evidence and funding-cluster detection generalize only as prose-plus-metadata today** (Section 6), not as a reusable computed instrument — the honest state of a real but partial capability.
- **Span-level source locators are not a solved system** — the current combination is capture-fidelity typing, a citation convention, and exact-match quote verification, which covers claim-level provenance for verbatim quotations specifically, not arbitrary sub-document reference.

**The direction of travel, stated as a mechanism, not a promise.** Oracle hardening moves a gate from unwarranted to warranted autonomy one step at a time: a rubric becomes a documented criterion, a documented criterion becomes a labelled regression suite, a regression suite becomes a validator, a validator becomes a test. The type-spec/validator spine already shipped in the framework (quote verification, schema conformance) is what that end state looks like when it lands. We are not asking to be judged on having finished this — we are reporting exactly how far it has gone, where it stalled, and why, with the one place it visibly failed on the record rather than edited out.

---

## Appendix: the one-command adversarial demo

**Claim:** this casebook's quotations pass its own checker, and you can falsify that yourself in one command.

```bash
commonplace-verify-quotes kb/lhc/notes kb/eggs/notes kb/covid/notes
# Checked 14 Markdown files: 127 match, 0 mismatch, 0 unresolved.
```

Now attack it: edit any `verbatim`-marked quotation in any note — drop a word, change a number, swap a term — and re-run the same command against that file. The checker reports the mismatch (the note's text, the snapshot's text, the file) and fails. Undo the edit and it passes again. There is no model in the loop for this check: the quoted string either is or is not present in the retained snapshot it cites.

Run structural conformance alongside it for the full deterministic picture (`commonplace-validate` takes one target at a time):

```bash
for c in kb/lhc/sources kb/lhc/notes kb/eggs/sources kb/eggs/notes kb/covid/sources kb/covid/notes; do
  commonplace-validate "$c"
done
```

Both are the *checking* path, not the *install* path — see `SUBMISSION-RUNBOOK.md` §1 for getting the pinned framework running from scratch.
