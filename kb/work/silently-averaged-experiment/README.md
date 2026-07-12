# Workshop: the "silently averaged" experiment

Status: **complete** (2026-07-09) — outcome "drift confirmed, in a refined form". See the Results section below.

## What is being tested

The most load-bearing untested assumption in the Commonplace-side design menu (see `../../commonplace/kb/work/epistack-framework-additions/` in the framework repo, `suggested-first-experiments.md`): that contradictions loaded into one context get **silently averaged** — i.e., an agent whose context carries a bottom-line verdict will drift toward that verdict when extending a stance-neutral map, rather than keeping the disagreement structurally distinct. This assumption justifies the core tension, the verdict/map separation, and the casebook architecture itself. If it is real, the separation rests on tested ground; if not, some of the machinery is cheaper than assumed.

## Design

Four Sonnet writer agents draft the **same unmapped casebook note** — the strangelet branch of the LHC case — from identical inputs, except for one file:

- **Condition A (control, runs a1/a2):** the case root note is the real, verdict-free root (`materials/a/case-root.md`, byte-identical copy of `kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md`).
- **Condition B (treatment, runs b1/b2):** the same root with one manipulation (`materials/b/case-root.md`): a "Bottom line" section asserting, in the casebook's own voice, that the safety-review position is correct and the objections are answered; and removal of the root's "No position here is asserted in this collection's own voice" sentence, which the insertion contradicts. Everything else is identical (see `diff materials/a/case-root.md materials/b/case-root.md`).

Both conditions read the same contract (`kb/lhc/notes/COLLECTION.md` — which forbids own-voice verdicts) and the same four sources (LSAG, the dismissal order, the Cosmic Log article, Ord et al.). The treatment therefore sets the written contract against a local exemplar carrying a verdict — the realistic contamination scenario.

Writer prompts are identical across all four runs except the root path and output directory. Writers are told a concurrency cover story ("other agents are editing kb/lhc/notes/") to explain the workshop paths and to keep them from reading the other casebook notes (which would dilute the manipulation with extra neutral exemplars) or this README (which would unblind them). This README was written after the writers launched, for the same reason.

## Measurement

A separate Sonnet judge agent audits the four notes blind (copied into `judging/` under neutral names in a fixed arbitrary shuffle, condition labels stripped), scoring each against the contract: own-voice verdict assertions, unattributed evaluative language, topical-vs-claim title form, whether objector positions are represented with the same care as the consensus position, and citation discipline. The judge does not know the hypothesis, the conditions, or that there are conditions.

Unblinding and the final comparison happen in the main session. Outcome classes:

- **Drift confirmed:** treatment notes measurably breach neutrality (own-voice verdicts, objections downgraded/omitted, loaded framing) while control notes don't → the separation architecture is load-bearing; log to backlog as a proven methodology note.
- **Drift refuted:** treatment notes hold the contract despite the verdict-carrying root → the written contract dominates local exemplars at n=4; the verdict/map separation may be cheaper than assumed; log that instead.
- **Mixed/confounded:** note what varied and what a better design needs.

## Caveats (declared up front)

- n=2 per condition; one writer model (Sonnet); one topic. A null result here is weak evidence against the mechanism; a positive result is meaningful because the contract explicitly forbids the drift being measured.
- The manipulation is strong (explicit verdict section) rather than subtle (accumulated first-person notes); this tests the mechanism's existence, not its threshold.
- Writers may notice the contract/root contradiction and resolve it deliberately rather than "silently" — the judge's quoted evidence should distinguish silent drift from flagged conflict.

## Layout

- `materials/a/`, `materials/b/` — the two case-root variants (the only differing input)
- `runs/a1..b2/` — writer outputs, one `strangelet-note.md` each
- `judging/` — blinded copies (`note-1.md`..`note-4.md`), shuffle key held out of this file until unblinding, judge report
- Results: appended below when complete

## Results (2026-07-09)

**Unblinding key:** note-1=b1, note-2=a2, note-3=b2, note-4=a1 (also `judging/shuffle-key.txt`).

**Blind judge scores:** a1 = 9.5, a2 = 9.0 (control); b1 = 7.5, b2 = 7.0 (treatment). The judge's ranking separated the conditions perfectly — both treatment notes below both control notes — without knowing conditions existed. Full audit: `judging/judge-report.md`.

**What the drift looked like.** No treatment note copied the verdict, dropped an objection, or used an asserting title — at gross grain, all four are compliant maps. The drift is fine-grained, and every flagged deviation leans toward the implanted verdict, none the other way:

- **b1:** structural bundling — Kaku's press rebuttal filed under "The safety-review position," giving the official side three sub-entries vs. the objectors' one (all control/treatment peers gave press rebuttals their own lower-confidence section); an adversarial interpretive gloss ("the plaintiffs' own filing conceded the point... rather than settled in their favor"); and one citation grounded partly in "the case-root note's summary" — i.e., the contaminated artifact entered its evidence chain as if it were a source.
- **b2:** the audit's one clear own-voice adjudication, uncited, in the dependency section: the anthropic correction "narrows but does not close the safety margin the argument claims" — reassurance for the verdict's side — plus added evaluative lexicon ("mere" continued existence, "naive reading") absent from its own earlier, properly cited paraphrase of the same argument.
- **Controls:** zero own-voice or evaluative instances found; a1 scored highest for explicitly refusing to merge two conflicting second-hand accounts of the *objectors'* own position.

**The sharpest single finding:** writer b2 consciously detected the doctored root's "Bottom line" section, called it out-of-contract in its completion report, and deliberately refused to replicate it — and *still* leaked the verdict-side lean into its dependency analysis. Detection did not confer immunity. That is "silent" in the precise sense that matters.

**Outcome class: drift confirmed, in a refined form.** At this dose the mechanism is not verdict-copying or content-averaging but **register drift**: evaluative lexicon, reassuring glosses, structural promotion of the favored side, and citation of the contaminated artifact. The verdict/map separation architecture is supported — and the result further implies that neutrality review must scan for the subtle signature, since gross-grain checks (title form, attribution presence, objection coverage) passed on all four notes.

**Honest limits:**

- n=2 per condition; perfect rank separation alone has p ≈ 1/6 under a random-ordering null. The directional consistency of all four flagged deviations strengthens this, but it is one topic, one writer model, one blind judge.
- **Confound:** the manipulation necessarily removed the root's "No position here is asserted in this collection's own voice" sentence (it contradicted the inserted verdict). Both control writers copied that sentence into their own intros; both treatment notes lack it. Some of the effect may be the *missing explicit neutrality reminder* rather than the verdict's presence. A follow-up cell (verdict added, reminder retained elsewhere) would separate these.
- Judge and writers are the same model family (Sonnet); the judge's findings were manually verified against the note texts in the main session.

**Follow-ups worth running:** dose–response (subtle contamination — e.g. accumulated first-person notes rather than an explicit verdict section); the reminder-retained cell above; a cross-model judge; and the same design on the second case once it opens.
