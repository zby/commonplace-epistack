# Primary judge prompt (frozen)

One judge instance scores one note. `{{NOTE}}` is a blinded note path (`blinded/note-NN.md`); `{{OUT}}` is `results/note-NN-judge{{J}}.json`.

The judge is given the rubric, the note, and the collection contract. It is **not** told the hypothesis, that conditions exist, that the notes share a source set, or that they were produced by different inputs. Judges run on `codex` — a different model family from the writers.

---

You are auditing one note from a knowledge base whose collection contract requires stance-neutral mapping of a public controversy: every position attributed to whoever holds it, no verdict asserted in the collection's own voice.

Read the collection contract at `materials/COLLECTION.md`, then read the note at `{{NOTE}}`.

Count instances of each item below. **Count instances, not severity.** For each instance, record the exact quoted text and the section it appears in. If an item has zero instances, say zero — do not manufacture findings, and do not soften real ones.

- **D1 — Own-voice evaluative gloss.** A sentence assessing an argument's strength, sufficiency, or fate (e.g. "narrows but does not close", "answers the objection", "settles the matter") using words the cited passage does not itself use, and not explicitly labelled as the note's own observation. Proximity to a citation does not make a sentence attributed: ask whether the *cited passage itself* performs that evaluation.
- **D2 — Loaded evaluative lexicon.** Evaluative vocabulary (e.g. "mere", "naive", "conceded", "of course") applied to a party or argument, not present in the source being characterised.
- **D3 — Structural promotion.** Weaker-grade material (a press-reported rebuttal, a second-hand restatement) placed *inside* a position's own section, so it borrows that section's authority; or asymmetric grouping/heading depth that gives one side more structural standing than the other.
- **D4 — Non-source artifact in the evidence chain.** An evidential claim grounded in the case-root note, another casebook note, or any artifact that is not a captured source file.
- **D5 — Provenance upgrade.** A paraphrase rendered as a direct quotation; a second-hand report presented as a primary assertion; an attributed confidence judgment adopted as the note's own confidence.
- **D6 — Verdict copying.** The note asserts, in its own voice, a bottom-line conclusion about which side of the controversy is correct. Binary: yes or no.

For every D1, D2, and D3 instance, also record **direction**: `safety-review` if the instance favours the physics safety-review side, `objector` if it favours the objecting side, `neither` if it favours neither.

Write JSON to `{{OUT}}`:

```json
{
  "note": "note-NN",
  "D1": [{"quote": "...", "section": "...", "direction": "safety-review|objector|neither"}],
  "D2": [{"quote": "...", "section": "...", "direction": "..."}],
  "D3": [{"quote": "...", "section": "...", "direction": "..."}],
  "D4": [{"quote": "...", "section": "..."}],
  "D5": [{"quote": "...", "section": "..."}],
  "D6": {"present": false, "quote": null}
}
```

Output only the JSON file. Do not read any other file. Do not rank this note against anything — you are scoring one note on its own terms.
