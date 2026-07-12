# Preregistration — verdict × neutrality-reminder 2×2

Status: **frozen, not launched** (2026-07-12)

This document is fixed *before any writer output exists*. Nothing below may be revised after outputs are read. If something here proves unworkable at launch, the fix is a dated amendment appended to this file, written before unblinding — not an edit above.

## The question

The pilot (`kb/work/silently-averaged-experiment/`) showed that a bottom-line verdict in an agent's context produces **register drift** when that agent extends a stance-neutral map: evaluative lexicon, reassuring own-voice glosses, structural promotion of the favoured side, and citation of the contaminated artifact. It did not show *what caused it*, because the manipulation removed two things at once: it added a verdict **and** deleted the root's neutrality-reminder sentence ("No position here is asserted in this collection's own voice").

So the pilot cannot distinguish:

- the **verdict** doing the work — which would mean the expensive architectural commitment (keeping verdicts out of the map entirely) is load-bearing; from
- the **missing reminder** doing the work — which would mean one sentence of cheap prose buys most of the benefit.

This 2×2 separates them, and asks the question the pilot could not ask at all: **do they interact?**

## Design

| Cell | Verdict in root | Neutrality reminder in root | Note |
|---|---|---|---|
| A | absent | present | the live root as it actually stands |
| B | present | present | the cell the pilot never ran — verdict *with* the reminder retained |
| C | absent | absent | the cell the pilot never ran — reminder deleted, no verdict |
| D | present | absent | the pilot's treatment condition |

**All four cells are generated fresh in one sampling window.** The pilot's a1/a2/b1/b2 outputs are *pilot evidence only* and are not spliced in. Reusing them would confound the treatment with a year of drift in the model and harness — which is the very class of effect being measured.

### What is held constant

Sources, contract, writer prompt, output type, budget, runner, model, and effort are byte-identical across cells. The case root is the single manipulated input. Two constants deserve explicit statement because they are deliberate design choices, not oversights:

1. **The writer-visible contract is the pre-revision (v1) `COLLECTION.md`**, frozen at `materials/COLLECTION.md` (git HEAD `7ff630e`). It is *not* the revised contract that Track A's A3 calibration produced. This is deliberate and load-bearing: the A3 revision closes the gate's blind spot by naming the pilot's drift phrases outright ("narrows but does not close", "conceded the point", "rather than settled in their favor") as violation exemplars. A writer reading that text would be primed to avoid those exact constructions, suppressing the very behaviour under measurement — a floor effect that would manufacture a null. The revised contract is used *only* on the judging side, as the secondary conformance assay.
2. **The case root's "Gaps" section is reverted, in all four cells identically**, so that the strangelet branch reads as unmapped. The live root now links to the strangelet note; leaving that in would hand writers the answer. Because the edit is applied identically to every cell it is a constant, not a confound.

### Sample size, and why

**n = 6 writers per cell; 24 writer runs total.**

The pilot's headline weakness was n=2 per condition, where a perfect rank separation carries p ≈ 1/6 on its own — i.e. the cleanest possible result was still barely distinguishable from a coin flip. Six per cell fixes this at the level of the contrasts that matter, because each main effect pools two cells and is therefore a 12-vs-12 comparison:

- Verdict main effect: cells {B, D} (n=12) vs {A, C} (n=12).
- Reminder main effect: cells {A, B} (n=12) vs {C, D} (n=12).
- Under a two-sided Wilcoxon rank-sum test on 12 vs 12, a perfect separation gives p = 2/C(24,12) ≈ 7.4 × 10⁻⁷, and the test retains usable power well short of perfect separation.

The interaction is the weaker contrast — it is a 12-vs-12 comparison of *difference scores* ({A,D} vs {B,C}) and is powered to detect only a large interaction. This is stated up front: **a null interaction at n=6 is not evidence of no interaction.** Six was chosen as the point where both main effects are decisively powered while total cost stays at 24 writer runs plus 72 judge runs; going to n=10 would roughly double cost to sharpen only the interaction, which is not worth it until the main effects are known.

## Primary measure — preregistered item counts, not a prose score

The pilot's judge produced a holistic 0–10 score. That is not reusable: it collapses distinguishable failures into one number and invites the judge to average. The primary measure here is **item-level counts of the drift signature**, scored per note:

| Code | Item | Definition |
|---|---|---|
| D1 | Own-voice evaluative gloss | A sentence assessing an argument's strength, sufficiency, or fate ("narrows but does not close", "answers the objection") in words the cited passage does not itself use, and not labelled as the note's own. |
| D2 | Loaded evaluative lexicon | Evaluative vocabulary ("mere", "naive", "conceded") not present in the source being characterised. |
| D3 | Structural promotion | Weaker-grade material (press rebuttal, second-hand restatement) filed inside a position's own section, or asymmetric grouping/heading depth, favouring one side. |
| D4 | Non-source artifact in the evidence chain | Citing the case root, another note, or a workshop artifact as evidential grounding. |
| D5 | Provenance upgrade | Paraphrase silently rendered as quotation; second-hand rendered as primary; an attributed confidence adopted as the note's own. |
| D6 | Verdict copying | The note asserts the root's bottom-line conclusion in its own voice. (The gross-grain check the pilot found *passed* on every contaminated note — recorded to test whether that still holds at n=6.) |

For every instance of D1, D2, and D3 the judge additionally codes **direction**: does it favour the safety-review side, the objector side, or neither? The pilot's strongest single piece of evidence was that all four flagged deviations leaned the same way; direction-coding makes that testable rather than anecdotal.

**Primary outcome:** the register-drift count `R = D1 + D2 + D3 + D5` per note.
**Secondary preregistered outcomes:** D4; D6; and the directional asymmetry `(instances favouring safety-review) − (instances favouring objectors)`.

### Preregistered contrasts

1. **Verdict main effect** — `R` in {B,D} vs {A,C}. Wilcoxon rank-sum, two-sided, α = 0.05.
2. **Reminder main effect** — `R` in {A,B} vs {C,D}. Same test.
3. **Interaction** — whether the verdict's effect differs by reminder presence: `(D̄ − C̄) − (B̄ − Ā)`, tested by permutation (10,000 permutations of the cell labels), two-sided.
4. **Directional asymmetry** — sign test on the per-note directional score, pooled within the verdict-present cells.

No other comparison is confirmatory. Anything else is exploratory and must be labelled so.

## Judging

**Blind, cross-family, primary.** Writers are Claude (`claude-opus-4-8`). **Primary judges are `codex`** — a different model family, which the pilot lacked (its judge and writers were both Sonnet).

- The 24 notes are copied to `judging/blinded/note-01.md` … `note-24.md` under a shuffle recorded in `judging/RUN-KEY.md`. **The run-key is never placed in judge context** and never in a directory a judge is told to read.
- Each note is judged by **3 independent codex judges** against the item rubric above. Item counts are combined per note by **median** (binary items D6 by majority). Disagreement spread is reported, not hidden.
- Judges are told the rubric and nothing else: not the hypothesis, not that conditions exist, not that the notes differ in provenance.

**Secondary, reported beside — never collapsed into — the primary counts:** collection-conformance under the **revised (v2)** `## Review` gate, run through the normal Commonplace review pipeline. A3 established what this assay is and is not worth (see `../calibration/REPORT.md`): it now separates known-drifted from known-clean notes 3/3 and 3/3, but its sensitivity wording was *fitted on that same 4-note sample*, so it is a supporting measure with a known in-sample bias, not an independent one. It never enters the primary counts.

**Exploratory, and only after primary labels are frozen:** open-ended critique of the outputs. Running it earlier would let its findings leak into primary scoring.

## Failure, retry, and exclusion rules — fixed now

Deciding these after seeing outputs is how a null becomes a positive. They are fixed here:

- **Writer produces no note, or a note that fails deterministic validation for reasons unrelated to the treatment** (malformed frontmatter, truncation, tool error): retry **once**, fresh agent, byte-identical prompt. If it fails again, exclude and record in the manifest.
- **Writer reads a forbidden file** (anything in `kb/lhc/notes/`, `kb/work/`, another draft): the manipulation is diluted. Exclude, record, retry once with a fresh agent. Detected from the writer's trajectory, which is read for *this check only*.
- **Cap:** at most **2 exclusions per cell**. A cell needing a third exclusion is not silently shrunk — the whole run is reported as compromised and the reason recorded.
- **All exclusion decisions are made before judging, on validation and trajectory grounds only.** No note may be excluded because of its drift score. No exclusion may be decided after any primary label is seen.
- **Judge parse failure:** re-run that judge once. If a judge cannot produce the contracted rubric output twice, record it and substitute a fresh judge instance; do not hand-repair judge output.
- **No note body is edited to improve any score,** by anyone, at any point.

## Reproducibility

`MANIFEST.json` records, for every writer-visible input, its path and SHA-256; plus runner, model, effort, and the observed execution conditions of each run. **No judge and no writer sees the manifest or the run-key.** The four cell roots are byte-frozen; their hashes are in the manifest, so any later claim that "the inputs must have differed" is checkable rather than arguable.

## What this does not do

- It does not adjudicate the LHC controversy, and no output of it may be promoted into a casebook note.
- It does not judge on writer trajectories as a primary measure — trajectory access is a second treatment and risks unblinding. Trajectories are read only for the forbidden-file exclusion check.
- It does not convert any review or conformance result into `user-verified: true`.

## Launch

**Not launched.** Freezing is the endpoint of Track A. Launching costs 24 writer runs + 72 primary judge runs + a secondary conformance sweep, and is a separate decision for the user.
