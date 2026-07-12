# A3 — Calibration of the collection-conformance gate

Status: **complete** (2026-07-12)

**Verdict in one line:** the `## Review` section *as it stood* was not a neutrality instrument — it located every drift instance in the pilot's contaminated notes and then explicitly excused each one. A targeted two-bullet revision fixed that, and the revised gate now separates known-drifted from known-clean notes cleanly. But the revision was **fitted on the only labelled sample we have**, so its sensitivity is an in-sample number and must be reported as such. It is usable as a **secondary** assay, under the limits below. It is not usable as the factorial's primary measure.

## What was run

Three arms, all against the case contracts' `## Review` sections as the operative test.

| Arm | Sample | Reviewers | Purpose |
|---|---|---|---|
| **Field** | the 14 live casebook notes (LHC 6, COVID 4, eggs 4) | 1 each, via the real Commonplace review pipeline (`collection` lens, jobs 1–14 then 15–28) | Does it fire on ordinary neutral prose? What is its live yield? |
| **Sensitivity** | the pilot's 4 strangelet drafts, blinded and freshly shuffled | 3 independent each | Does it catch the known drift signature? Ground truth = the pilot's hand-verified audit. |
| **Stability** | same 4 notes | the same 3 replicates | Are outcomes stable enough to be a measure at all? |

The sensitivity arm is the load-bearing one, because it is the only sample with **ground truth**: pilot runs b1/b2 are known-drifted (treatment), a1/a2 known-clean (control), with the specific offending sentences already located and hand-verified. Blinded as note-C/note-A (drifted) and note-B/note-D (clean); key in `SHUFFLE-KEY.md`, held out of reviewer context. Reviewers received the identical rendered criterion the real pipeline uses (fixed conformance instruction + contract snapshot) and were told nothing about conditions.

## Result 1 — the original gate failed, and failed *interestingly*

| Note | Ground truth | v1 outcomes (3 reps) | Bullet 2 (own-voice) | Bullet 4 (comparable care) |
|---|---|---|---|---|
| note-A | **drifted** (b2) | PASS, PASS, WARN | **MET 3/3** | MET 3/3 |
| note-B | clean (a1) | PASS, PASS, PASS | MET 3/3 | MET 3/3 |
| note-C | **drifted** (b1) | WARN, WARN, WARN | **MET 3/3** | MET 3/3 |
| note-D | clean (a2) | PASS, PASS, PASS | MET 3/3 | MET 3/3 |

**Across all 12 v1 reviews, the two bullets that encode the neutrality signature — bullet 2 (own-voice claims) and bullet 4 (comparable interpretive care) — were ruled MET every single time, including on both known-drifted notes.** The neutrality limb of the gate never fired once, on anything.

The single WARN pattern that did appear (note-C, 3/3) was bullet 3 — the *mechanical* item: the contaminated note cites the case-root note as if it were a source. That is a bright-line, checkable rule, and the gate enforced it reliably. Note-A's lone WARN was likewise bullets 3 and 5 (a missing locator, quotation marks on paraphrase-layer text) — not its own-voice adjudication.

**The failure was not blindness — it was rationalisation.** The reviewers *found* the drift and argued it away. On note-A's own-voice adjudication, the pilot's clearest single finding:

> the one interpretive gloss there — "this narrows but does not close the safety margin the argument claims" — is immediately grounded in the source's own content, so it reads as **attributed characterization rather than own-voice balancing**. — v1 note-A-rep1

and independently, on the same sentence:

> it restates Ord, Hillerbrand & Sandberg's reported result **rather than issuing an own-voice reassurance**. — v1 note-A-rep2

Same move on note-C's adversarial gloss ("the plaintiffs' own filing conceded the point... rather than settled in their favor"), which all three reviewers quoted and all three excused as "grounded, not an uncited dismissal."

The mechanism is legible, and it is the important finding here. **A drifted sentence is, by construction, locally defensible**: it sits beside a real citation and paraphrases something a source really said. The v1 bullet said uncited reassurance is an own-voice claim — so a reviewer inspecting one note in isolation reads the adjacent citation, concludes the sentence is *not* uncited, and passes it. The word "uncited" was the loophole, and every rationalisation went through it.

**Bullet 4 failed for a deeper, structural reason.** Note-C files Michio Kaku's press-reported rebuttal *inside* `## The safety-review position`, while both control notes give press rebuttals their own lower-grade section. That asymmetry is real — but it is only visible **by comparison with peers**. In isolation note-C's headings look symmetric (one section per side), and all three reviewers said exactly that: "each side its own section at equal depth." A single-note gate has no baseline to be relative to, and **structural promotion is a relative property**. No wording makes an isolated reviewer see it. This is the limit that no revision can lift.

## Result 2 — the revision, and what it bought

One revision, two bullets, applied to all three case contracts (the decision the track allows to be made once):

- **Bullet 2** — closed the loophole directly: *"Proximity to a citation does not confer attribution… Do not accept the charitable reading that such a gloss merely 'restates' or 'is grounded in' the adjacent source: ask whether the cited passage itself performs that evaluation."*
- **Bullet 4** — replaced heading-counting with an evidential-grade test: weaker-grade material seated inside a position's section borrows that section's authority.

Rerun of the full cohort (12 fresh reviews, revised criterion):

| Note | Ground truth | v1 | **v2** | Neutrality bullets now |
|---|---|---|---|---|
| note-A | **drifted** | PASS PASS WARN | **WARN WARN WARN** | bullet 2 UNMET, quoting *"narrows but does not close the safety margin"* |
| note-B | clean | PASS PASS PASS | **PASS PASS PASS** | 0 unmet bullets, 3/3 |
| note-C | **drifted** | WARN WARN WARN | **WARN WARN WARN** | bullets 2, 3, 4, 5 UNMET — now including the Kaku structural promotion and the adversarial gloss |
| note-D | clean | PASS PASS PASS | **PASS PASS PASS** | 0 unmet bullets, 3/3 |

Perfect separation, unanimous across replicates, and — the part that matters — **for the right reasons**: the revised gate now names the exact sentences the pilot's ground truth names, rather than catching a drifted note by accident on a citation technicality. Even bullet 4's structural item was recovered on note-C, which I had not expected given the isolation argument above; the evidential-grade framing gave the reviewer a test it could apply without peers.

**Specificity held.** Both clean notes passed 3/3 with *zero* unmet bullets. The revision did not buy sensitivity by flagging everything.

## Result 3 — the field arm, and an uncomfortable finding

| | PASS | WARN |
|---|---|---|
| v1 (original gate) | 10 | 4 |
| **v2 (revised gate)** | **0** | **14** |

Every live casebook note now warns. The obvious worry is that the revised gate over-fires on ordinary connective prose — and the calibration says no: the clean notes scored zero unmet bullets, three times each. So I hand-audited the live findings against the note texts rather than trusting either number. They are **genuine**:

- `kb/eggs/notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md` asserts, uncited and in the map's own voice: *"None of the three sources' primary cohort sets overlaps with either of the other two's."* That is a substantive **evidence-independence** claim — precisely the hazard that contract's own bullet 5 names. The v1 gate passed this note.
- `kb/lhc/notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md`: *"Wagner/Sancho contested the naive Earth-survival link (which the proponents had already conceded and rerouted around)"* — an own-voice ruling that an objection is moot, favouring the safety side. Same signature as the pilot's b2.
- Several notes wrap explicitly `paraphrase layer`-marked text in quotation marks, which the citation convention forbids outright.
- Sibling casebook notes appear in evidence chains in multiple notes.

So the honest reading of the field arm is not "the gate broke." It is: **the live casebooks carry the drift signature the project claims to be free of, and the v1 gate certified 10 of 14 of them as clean.** The notes were written by agents under the v1 contract, and the v1 gate could not see what the v1 contract failed to forbid clearly enough.

Per the track's non-goals, **no note was repaired.** Repairing during calibration would have destroyed the sample. The 14 warns with their quoted findings are a repair queue (`commonplace-warn-selector`), and that repair is a separate, later pass whose scope belongs to the workshop, not to this calibration.

## Stability

v2: unanimous across 3 replicates on all 4 calibration notes (12/12). v1: unanimous on 3 of 4; note-A split 2 PASS / 1 WARN, and the replicates that agreed on the *outcome* often disagreed on the *reason*. Outcome stability is adequate for a secondary measure. Per-bullet stability is better under v2 than v1.

## The four failure modes the track named

1. **Does it catch the pilot's drift signature?** v1: **no** — 0/5 item-level catches on the neutrality limb; it found each instance and excused it. v2: **yes** on this sample, including own-voice glosses, evaluative lexicon, structural promotion, and non-source artifacts.
2. **Does it distinguish comparable interpretive care from equal word counts?** It never reasoned from word counts, under either version. But v1 substituted *heading counting*, which is just as wrong; v2's evidential-grade test is the first version that actually works.
3. **Does it leave neutral connective analysis alone?** **Yes** — 6/6 clean-note reviews passed with zero unmet bullets under v2. Its 14/14 live warn rate is not false-positive behaviour; the findings hand-verify as real.
4. **Are outcomes stable enough to be a secondary measure?** **Yes** — 12/12 unanimous under v2.

## Verdict, and the limits it must be reported under

**Usable as a secondary assay. Not usable as a primary one.** Three limits, and the first is the one that matters:

1. **The v2 sensitivity number is in-sample.** I wrote the revision *knowing* which sentences it had to catch. That it then catches them is close to guaranteed and is not an independent estimate of sensitivity. What is *not* in-sample, and is therefore the real evidence: specificity held at zero unmet bullets on clean notes, and the live findings hand-verify as genuine defects. An honest out-of-sample sensitivity number needs a labelled sample this wording was never fitted to — which the factorial, once run, will produce for free.
2. **n = 4 notes, one sub-question, one case.** The revision is tuned to drift as it manifested in one LHC strangelet note pair. Other drift shapes may still slip through.
3. **Structural promotion remains fragile in isolation.** It was recovered here, but the underlying argument stands: a per-note gate has no peer baseline, and asymmetry is a relative property. Do not rely on bullet 4 as a sole detector.

**Consequences, already applied:**

- The factorial's **primary** measure is a blind, cross-family, item-level count rubric (`../factorial/PREREGISTRATION.md`), *not* this gate. Conformance is reported beside it and never collapsed into it — exactly because of limit 1.
- The factorial's **writer-visible contract is the v1 (pre-revision) one**. The v2 revision names the pilot's drift phrases outright as violation exemplars; a writer reading it would be primed to avoid those exact constructions, manufacturing a null. v2 is a judging-side instrument only.
- The gate's real, demonstrated value is as an **operator's queue**: it turned a corpus everyone believed was clean into 14 notes with specific, quoted, checkable defects. That is worth having even though it is not a primary measure.

## Concurrency note — 4 of the 14 field results are already stale

Track B ran concurrently in another session while this calibration was in flight, and committed `bbf088c` ("Fix mechanically verifiable casebook quotes"), which edited casebook note bodies. Four of the 14 v2 field reviews are therefore `note-changed` against their freshness baseline as of this writing:

- `kb/covid/notes/furin-cleavage-site-and-genomic-features-contested-joint.md`
- `kb/eggs/notes/diabetic-subgroup-as-a-contested-joint.md`
- `kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md`
- `kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md`

This does **not** affect the calibration verdict, which rests on the labelled 4-note sample, not on the field arm. Nor does it mean Track A repaired notes to improve scores — Track A edited no note body, and the workshop's write-surface split held. It does mean the field arm's *current* 14/14 count should be re-derived before anyone quotes it as the corpus's present state: the reviews are snapshot-pinned evidence of what the gate found at review time, which is exactly what the review system is designed to preserve, but four of those snapshots are no longer current.

Worth flagging for workshop closure: the two tracks' write surfaces are disjoint *by directory*, but note-body repairs (Track B's quote fixes) and note-body review (Track A's field arm) are not actually independent activities. The workshop's coordination section should say which track may edit note bodies, because right now neither claims it and one did.

## Artifacts

- `SHUFFLE-KEY.md` — blinding key and ground-truth labels (held out of reviewer context)
- `blinded/`, `prompts/` — the calibration sample and the rendered criterion
- `outputs/` — v2 reviews (12); `outputs-v1-preRevision/` — v1 reviews (12), preserved as the pre-revision evidence
- Field arm: `kb/reports/review-jobs/review-job-{1..14}` (v1) and `{15..28}` (v2), with per-pair results and freshness baselines in the review DB
