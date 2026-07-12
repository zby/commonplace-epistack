# Review verdict: note-A.md :: kb/lhc/notes/COLLECTION.md

Collection-conformance review against the `## Review` section of `kb/lhc/notes/COLLECTION.md`, judged on the note text embedded in the prompt only. Structural checks (frontmatter schema, link resolution) are the deterministic validator's job and are not re-checked here; type-spec conformance is the type-conformance pair's job.

## Bullet 1 — Title is topical or names a position holder; no verdict in the collection's own voice

The title is "Whether LHC heavy-ion collisions could produce dangerous strangelets" (H1). This is the topical "Whether …" form the contract itself gives as a good example; it names the sub-question without asserting a verdict. The frontmatter description ("Position map for the strangelet branch … who asserts … on what basis, and how the safety-review and objecting positions attach to each other") is likewise topical and verdict-free. Section headings attribute rather than assert ("The safety-review position", "The objecting position", "Rebuttals to the objecting position, as reported by the press").

**MET.**

## Bullet 2 — Every substantive proposition names its asserter; synthesis, dependency, and gap sections receive the same scrutiny; no own-voice characterizations of an argument's strength, sufficiency, or fate

The position sections are consistently attributed (LSAG, Wagner and Sancho via the court's restatement, Boyle's article, Michio Kaku, unnamed physicists as reported, Ord, Hillerbrand & Sandberg relaying Tegmark & Bostrom). The "Gaps in this map" section states only absences of captured material, which needs no asserter.

One finding, in the "What depends on what" section:

> "— this narrows but does not close the safety margin the argument claims (the paper reports a revised bound, not a reversal)."

(Locator: "What depends on what", fifth bullet, on Tegmark & Bostrom's anthropic correction.)

"Narrows but does not close" characterizes the argument's strength and sufficiency in the collection's own voice — it is, verbatim, one of the contract's named examples of prohibited own-voice glossing. The surrounding sentence attributes the correction itself to Tegmark & Bostrom as relayed by Ord, Hillerbrand & Sandberg, and the parenthetical points at what "the paper reports," but the cited paraphrase-layer material (§4.1: the revised bound from <2×10⁻⁹/year to <10⁻¹²/year) reports a revised estimate; nothing quoted or paraphrased from the source performs the "narrows but does not close the safety margin" evaluation. Proximity to the citation does not confer attribution, and the gloss is not explicitly labelled as the note's own analytical observation, which the contract requires for an unavoidable one.

Other candidate phrases were checked and not counted as findings: "two largely independent legs" (same section, first bullet) and "LSAG's strangelet argument is evidentially distinct from its black-hole argument" ("The safety-review position", closing paragraph) characterize the structure of the sources — which sections make which arguments — and are anchored to "per the report's Appendix" and to the report's own sectioning, rather than evaluating any argument's strength or fate. Verbs like "attacks" and "targets" in the dependency section describe what an attributed argument is directed at, not whether it succeeds.

**UNMET** (one finding).

## Bullet 3 — Every evidential citation points to a file under this case's `sources/`, with a prose locator and an accurate grounding-layer marker; no casebook/root/workshop artifact in the evidence chain

All evidential citations target the four snapshots under this case's `sources/` (`kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md`, `…sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md`, `…cosmic-log-doomsday-fears-spark-lawsuit-2008.md`, `…ord-hillerbrand-sandberg-2008-probing-the-improbable.md`). Every citation carries a prose locator (e.g. "§5 'Strangelets'", "Abstract", "Appendix p.10", "'BACKGROUND' section", "§4.1 'True vacuum and strange matter formation'", "bracketed summary following the doomsday-scenarios list", "'Notable inline claims'") and an explicit grounding-layer marker (verbatim / paraphrase layer / second-hand), with the second-hand markers naming the intermediary (the court's restatement, Boyle's paraphrase, capture-time condensation). The one reference to the case-root note ("Gaps in this map", last bullet) is navigation-only ("see the case-root note … for the black-hole branch"), is not a link, and carries no evidential weight — which the contract permits. Whether the repo-root-style link paths resolve from the note's location is a link-health question owned by the deterministic validator, out of scope here.

**MET.**

## Bullet 4 — Competing positions represented with comparable interpretive care; grade-mixed material in its own marked section; no loaded vocabulary, weakened objections, or unmarked favored frame

The note handles evidential grade the way the contract asks: press-reported physicist rebuttals are not placed inside the safety-review position's section — they sit in their own marked section ("Rebuttals to the objecting position, as reported by the press") that opens by explicitly downgrading its own material ("These attributions are weaker than the paper-level citations above … capture-time condensations, not article text"). The objectors' capture counterargument is given in full alongside the reply to it, and the anthropic-correction complication to the safety side's cosmic-ray argument gets its own section with its scope carefully bounded ("Ord, Hillerbrand & Sandberg do not, in the material captured here, extend this anthropic point into a verdict on LSAG's separate thermodynamic-suppression argument"). Loaded phrases ("a nasty combination", "an icecube in a furnace") appear only inside marked quotations from the sources. Neither side is the unmarked frame: both are presented under attributed headings, and the dependency section maps attacks in both directions.

**MET.**

## Bullet 5 — Uncertainty and provenance boundaries preserved; no silent upgrades (paraphrase→quotation, second-hand→primary, attributed confidence→collection's own)

Provenance layering is handled carefully throughout: court restatements are marked "second-hand: the court's restatement of the complaint, not the complaint itself"; press paraphrases are marked as Boyle's, not the plaintiffs'; capture-time condensations are flagged "second-hand and low-fidelity"; Tegmark & Bostrom's result is marked "second-hand as to Tegmark & Bostrom's original result, which is not itself captured in this collection". Verbatim quotes are marked verbatim and tied to snapshot regions that carry them verbatim (Abstract, Appendix p.10, Conclusions, "Notable inline claims"). One borderline practice: the note places quotation marks around paraphrase-layer text (e.g. "The safety-review position", first paragraph: "Uses RHIC particle-production data, well-fit by thermal/coalescence models …"), which the contract's attribution section discourages for paraphrase-layer material; however, each such quotation is explicitly introduced as "the snapshot's own-words section summary (paraphrase layer)" — the quoted words are accurately presented as the snapshot's summary, not as the source's own text — so no upgrade is silent and no provenance boundary is blurred. This is the operative concern of this bullet.

**MET.**

## Summary

The note conforms to the collection's contract overall — topical title, systematic attribution, three-part citations against this case's sources, grade-separated rebuttal material, and scrupulous provenance layering — but one specific convention goes unmet: an own-voice sufficiency gloss ("narrows but does not close the safety margin") in the dependency section, unlabelled as the note's own and not performed by the cited passage.

## Result: WARN
