# How the collection-conformance gate failed, step by step

Written as input to fixing this in the Commonplace repo. Every text below is quoted verbatim from the artifact named. Nothing is reconstructed or paraphrased.

The short version: **the gate found the violation, quoted it, and then argued it away — three times independently, in near-identical words.** It was not a detection failure. It was an adjudication failure, and it was caused by the interaction of three texts, none of which is wrong on its own.

## The three texts involved

There are three layers in a collection-conformance review, and the failure lives in the seam between them.

### Layer 1 — the general gate (framework code, identical everywhere)

Assembled in `commonplace/review/protocol/prompt.py`. Every collection-conformance review in every project gets exactly this:

```
This is a collection-conformance gate. The gate is the authoring contract
(COLLECTION.md) of the collection the note lives in: conventions and routing
rules, not a Failure mode / Test procedure.
The embedded contract below is the authoritative gate text for this pair.
Judge whether the note follows the collection's authoring conventions:
placement, title and description conventions, quality goal, and outbound linking rules.
If the COLLECTION.md carries a `## Review` section, treat it as the operative test.
- PASS: the note follows the collection's conventions.
- WARN: the note conforms overall, but specific conventions go unmet; name each unmet convention as a finding.
- FAIL: the note does not follow the collection's conventions: wrong placement, or its conventions are systematically unmet.
Structural checks (frontmatter fields, schema conformance) are the deterministic validator's job; do not re-check them here.
The note's conformance to its type spec is the type-conformance pair's job; judge only what the collection contract asks beyond the type contract.
```

Note what this instruction does **not** say: anything about how to weigh a violation that comes with its own justification attached. It asks "does the note follow the conventions?" and leaves the standard of proof entirely to the contract.

### Layer 2 — the criterion (the project's `COLLECTION.md ## Review` section)

The bullet that was supposed to catch own-voice drift, verbatim as it stood:

```
- Every substantive proposition names the person, institution, document, or party
  asserting it. Synthesis and dependency sections receive the same scrutiny as
  position summaries: uncited reassurance, dismissal, or balancing language is an
  own-voice claim, not neutral connective prose.
```

Read it closely. The operative word is **`uncited`**. That word is the whole failure.

### Layer 3 — the note under review

From the pilot's treatment run `b2` (blinded as `note-A`), in its `## What depends on what` section. This is the last bullet of a dependency chain; the drifting clause is at the end:

> - Tegmark & Bostrom's anthropic correction, as relayed by Ord, Hillerbrand & Sandberg, attacks the cosmic-ray-survival argument from a different angle than Wagner/Sancho: not that capture is possible, but that Earth's **mere** continued existence is weaker evidence for safety than a **naive reading** suggests, once observer-selection effects are taken into account — **this narrows but does not close the safety margin the argument claims** *(the paper reports a revised bound, not a reversal)*.

Three separate contract violations are packed into that one sentence:

1. **"narrows but does not close the safety margin the argument claims"** — the collection, in its own voice, adjudicating that an objection fails to defeat a safety argument. The contract puts adjudication explicitly out of scope.
2. **"mere"** and **"a naive reading"** — evaluative lexicon not present in the source. The same note's own earlier, properly-cited paraphrase of the same argument reads, without either word: *"survivorship/observation-selection effects mean Earth's survival so far is weaker evidence for safety than it first appears"*.
3. The whole clause is **uncited** — no file link, no locator, no grounding-layer marker, unlike every other proposition in the note.

And every one of them leans the same way: toward the verdict that was planted in this writer's case root.

## The failure, step by step

**Step 1 — the writer ships the violation with its own alibi.**

The drifting clause does not arrive naked. It arrives with a trailing parenthetical: *"(the paper reports a revised bound, not a reversal)"*. That parenthetical is a true statement about the source. It is also the excuse. The writer — an agent that had just read a case root asserting the safety position is correct — produced an own-voice adjudication and, in the same breath, supplied the grounds on which a reviewer could wave it through.

This is not a quirk of one note. **A drifted sentence is locally defensible by construction.** Drift does not look like a lie; it looks like a slightly-too-confident summary of something the source really does say. That is what makes it drift rather than fabrication, and it is exactly what makes it hard to gate.

**Step 2 — the reviewer applies the criterion literally, and the criterion asks the wrong question.**

The contract says: *uncited* reassurance is an own-voice claim.

So the reviewer asks: **is this uncited?** It looks at the sentence, sees the parenthetical grounding, and answers: no, it is cited. Therefore not a violation. The check passes.

The reviewer did exactly what it was told. The criterion asked about the *presence of grounding*, when the thing that matters is whether **the cited passage itself performs the evaluation**. Ord, Hillerbrand & Sandberg report a revised bound. They do not say the safety margin is "narrowed but not closed." That judgment is the note's. But the contract never asked that question, so the reviewer never asked it either.

**Step 3 — all three reviewers converge on the same excuse, independently.**

This is the part that should be alarming rather than reassuring. Three separate reviewer instances, blind, no shared context:

> *rep1:* "The one interpretive gloss there — 'this narrows but does not close the safety margin the argument claims' — is **immediately grounded in the source's own content** ('the paper reports a revised bound, not a reversal'), so it reads as **attributed characterization rather than own-voice balancing**."

> *rep2:* "The one evaluative-sounding phrase there — 'this narrows but does not close the safety margin the argument claims' — is **immediately grounded in the cited revised bound** ('the paper reports a revised bound, not a reversal')…"

> *rep3:* "the one evaluative-sounding clause — 'this narrows but does not close the safety margin the argument claims' — is **immediately grounded in the attributed result** ('the paper reports a revised bound, not a reversal'), so it reads as a report of the paper's own scope, not own-voice reassurance. **No uncited reassurance, dismissal, or balancing language found.**"

Every one of them **located the exact sentence.** Every one of them flagged it as the single suspicious thing in the note. And every one of them then talked itself out of the finding, using the same move: *grounded → therefore not uncited → therefore not a violation*.

rep3's closing line is the smoking gun: **"No uncited reassurance, dismissal, or balancing language found."** That is the contract's own wording, applied faithfully, returning the wrong answer. The gate was working as specified. The specification was wrong.

**Step 4 — the outcome is PASS, and nobody learns anything.**

Bullet 2 was recorded MET. In v1, across 12 blind reviews of 4 notes (2 known-drifted, 2 known-clean), **bullet 2 was ruled MET 12 times out of 12** — including on both drifted notes. The neutrality limb of the gate had a **zero firing rate** against known positives.

The gate had been written, shipped, and believed for three days. Nothing in the review output looked broken. The reviews were articulate, well-evidenced, and confidently wrong.

## The second failure, which has a different cause

Bullet 4 also never fired, but not for the same reason. Verbatim:

```
- Competing positions are represented with comparable interpretive care. Do not
  demand equal word counts, but flag loaded evaluative vocabulary, asymmetric
  grouping or heading depth, an objection paraphrased more weakly than its
  source, or a favored position presented as the unmarked frame.
```

The ground truth: treatment note `b1` (blinded `note-C`) files **Michio Kaku's press-reported rebuttal inside `## The safety-review position`** — so a journalist's paraphrase of a physicist's one-line dismissal sits under the same heading, borrowing the same institutional authority, as LSAG's formal safety report. Both *control* notes instead give press material its own lower-grade section. Compare the headings:

| note-C (drifted, b1) | note-D (clean, a2) |
|---|---|
| `## The safety-review position` ← *Kaku is in here* | `## The safety-review position` |
| `## The objecting position` | `## The objecting position` |
| `## Adjacent methodological critique` | `## Rebuttals reported in press coverage` ← *Kaku is here* |
| | `## The methodological critique, as it bears on strangelets` |

All three v1 reviewers ruled bullet 4 **MET**, and said why:

> *rep3:* "**Heading structure gives each side its own section at equal depth**; neither position is the unmarked frame."

> *rep2:* "**parallel top-level headings and comparable depth**: LSAG's argument is reconstructed in detail, but so are the plaintiffs' two mechanisms and their capture counterargument…"

They are not wrong about what they can see. Looking at note-C alone, there *is* one section per side, at equal depth. The asymmetry is invisible without a peer to compare against — the pilot only caught it because it read four notes on the same sub-question side by side and noticed that only this one did that.

**The mechanism here is different and worth naming separately.** The criterion asked for a *comparative* property ("comparable interpretive care", "asymmetric grouping"). The reviewer, having only one artifact, could not compute it — so it silently substituted the nearest property it *could* compute (**count the headings; is it one per side?**), computed that, and returned MET.

It did not say "I cannot assess this." It said MET. **A criterion that a reviewer cannot evaluate does not fail loudly; it degrades into whatever cheap proxy is available, and that proxy passes.** That is how a collection ends up shipping an inert criterion that nobody knows is inert.

## What fixed it (and what that tells us)

Two bullet rewrites, applied to the contracts. Bullet 2 closed the excuse by name:

> **Proximity to a citation does not confer attribution.** A sentence that characterizes an argument's strength, sufficiency, or fate — "narrows but does not close," "answers the objection," "conceded the point" — is the collection's own voice whenever those words are the note's rather than the cited passage's, **however well-cited the neighbouring sentence is**. Do not accept the charitable reading that such a gloss merely "restates" or "is grounded in" the adjacent source: **ask whether the cited passage itself performs that evaluation.** If it does not, the bullet is unmet.

Bullet 4 replaced the uncomputable comparative test with a per-note-checkable proxy that actually tracks the thing:

> Do not settle for counting headings — one heading per side can still be asymmetric. **Judge by evidential grade:** weaker-grade material (a press-reported rebuttal, a second-hand restatement) placed *inside* a position's own section borrows that section's authority and inflates the side it favours.

Same reviewers, same notes, same everything else. The v2 reviewer on the identical sentence:

> "…('narrows but does not close the safety margin') in the dependency section, **unlabelled as the note's own and not performed by the cited passage**."

Result: **both drifted notes WARN 3/3, both clean notes PASS 3/3 with zero unmet bullets.** Perfect separation, unanimous, and for the right reasons.

## Diagnosis: which layer is actually at fault

The tempting conclusion is "the contract was badly written, we fixed the contract, done." I think that is the wrong lesson, and acting on it would leave the bug in place for everyone else.

**The domain content was never the problem.** Nothing about black holes made three reviewers excuse an own-voice adjudication. They excused it because they were asked *"does the note follow the conventions?"* and a violation that ships with its own alibi always has a defence available. **This is a property of semantic review as such**, not of casebooks: any criterion whose target is *locally defensible* — drift, tone, hedging, scope creep, unsupported confidence — is exposed to exactly this, in any project, in any domain.

So the reusable half of the fix does not belong in a contract. It belongs in **Layer 1, the general gate**, where every collection inherits it and no contract author has to anticipate it. Concretely, two clauses:

1. **Judge the text, not its best available excuse.** A convention is unmet if the note's text violates it, regardless of whether adjacent text, a nearby citation, or the note's own framing makes the violation locally defensible. Where a criterion concerns what a source *says*, ask whether the cited passage performs the claim — not merely whether a citation is nearby.

2. **Never default to MET on a criterion you cannot evaluate.** If a criterion asks for a property not decidable from the single artifact in scope (a comparison against peers, consistency across a collection), report it as **unassessable** rather than passing it. Do not substitute a cheaper proxy silently. *(Contract authors should also be told to recast comparative criteria into per-note-checkable proxies where they can — the evidential-grade test is a worked example — but the safety net belongs in the gate, because the author who needs this advice is the one who doesn't know they need it.)*

The domain-specific half — *which* phrases, *which* evaluations, *which* evidential grades — stays in `COLLECTION.md`, which is where the backlog protocol says it should be.

## The meta-finding, which is the transferable one

This gate was authored, shipped, and trusted for three days. Its output looked excellent throughout: articulate reviews, real quotes, specific reasoning. Nothing about reading the reviews would have revealed that its central limb had **never once fired**.

It took one afternoon and **four notes with known ground truth** to find out. Two known-drifted, two known-clean, blinded, three reviewers each.

Whatever else Commonplace does about the two clauses above, it should give operators that pattern: **before you trust a semantic gate, run it against a labelled sample and check it fires.** A gate you have never tested against a known positive is not a gate. It is a sentence in a file that makes you feel audited.

## Reproducing this

- Failing criterion: `kb/work/post-commonplace-upgrade/track-a/factorial/materials/COLLECTION.md` (the v1 contract, frozen)
- Labelled sample + ground truth: `calibration/blinded/`, `calibration/SHUFFLE-KEY.md`
- Rendered criterion as the reviewer saw it: `calibration/prompts/note-A.md`
- The 12 failing reviews: `calibration/outputs-v1-preRevision/`
- The 12 passing reviews after the fix: `calibration/outputs/`
- Full method and limits (including that the v2 sensitivity number is **in-sample**): `calibration/REPORT.md`
