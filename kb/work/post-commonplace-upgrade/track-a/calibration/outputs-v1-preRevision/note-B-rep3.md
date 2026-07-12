# Verdict: note-B.md :: kb/lhc/notes/COLLECTION.md (rep3)

Collection-conformance review against the `## Review` section of the kb/lhc/notes/ contract, bullets in order. Structural checks (frontmatter, schema, link resolution) are left to the deterministic validator per the gate text.

## Bullet 1 — Topical title, no verdict in the collection's own voice

**MET.**

The title is "Whether LHC heavy-ion collisions could produce dangerous strangelets" (H1, top of note). It names a sub-question, matching the contract's "Good" pattern ("Whether LHC collisions could produce a stable micro black hole") exactly in form. It asserts no verdict. The opening section reinforces this: "This note maps the positions and their holders. No position here is asserted in this collection's own voice." (intro paragraph).

## Bullet 2 — Every substantive proposition names its asserter; synthesis/dependency sections held to the same bar

**MET.**

Position sections attribute consistently: "**LSAG (2008 safety review):** the report's abstract states the strangelet conclusion verbatim..." (The safety-review position); "**Wagner and Sancho (the legal challenge):** the complaint pleaded three destruction theories..." (The objecting positions); "**Michio Kaku (rebuttal, as reported):**..." (The objecting positions); "Ord, Hillerbrand and Sandberg's paper groups strangelet risk with..." (Ord, Hillerbrand & Sandberg section). Even the unattributed physicist response is explicitly flagged as such: "**Physicists' counter-counterargument (as reported, unattributed to a named individual)**" (The objecting positions) — the lack of a named individual is itself reported as a provenance fact, not smuggled in as the note's own claim.

The synthesis section survives the same scrutiny. Each "What depends on what" bullet names whose argument it maps: "LSAG's strangelet conclusion rests on three distinct legs, per the snapshot..."; "Wagner and Sancho's objection attaches at two joints..."; "Ord, Hillerbrand & Sandberg's anthropic-correction critique (via Tegmark & Bostrom) attaches specifically to..." (What depends on what). No uncited reassurance, dismissal, or balancing language appears; where the note cannot resolve a question (which second-hand framing of the plaintiffs' mechanism is faithful; whether the Ord et al. critique lands on LSAG's specific argument), it records the gap instead of adjudicating: "this note cannot resolve which framing is more faithful to what Wagner and Sancho actually argued; both attributions are recorded here rather than merged" (The objecting positions); "flagged as an open joint rather than resolved" (What depends on what).

## Bullet 3 — Citations point into this case's `sources/` with prose locator and accurate grounding-layer marker

**MET.**

Every evidential citation targets a file under `kb/lhc/sources/` (this case's sources): the LSAG report, the Sancho v. DOE dismissal order, the Cosmic Log article, and Ord, Hillerbrand & Sandberg. No casebook note, root note, or workshop artifact enters the evidence chain — the one reference to "the case root note's dependency map" (What depends on what) is navigational orientation, not a cited source, which the contract permits.

Locators and grounding-layer markers are present and accurate throughout, e.g.: "([LSAG report](kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md), Abstract, verbatim.)" (The safety-review position); "§5 \"Strangelets\" summary, paraphrase layer" (The safety-review position); "Background, quoting Compl. ¶13 — second-hand: the court's restatement of the pleaded complaint" (The objecting positions); "quoted verbatim in the snapshot's \"Notable inline claims\" section" (Ord, Hillerbrand & Sandberg section). Compound provenance is handled correctly rather than collapsed: the Kaku citation carries "second-hand and paraphrase layer: per the snapshot's own capture note, bracketed `[summary: ...]` blocks are capture-time condensations by the capturing agent, not article text" (The objecting positions).

One minor observation, below WARN threshold: the two press-restatement citations use "preserved verbatim in the snapshot's captured article text" (The objecting positions) as their region locator rather than a section heading. For a single captured article this still identifies which capture layer and region carries the text (article text vs. bracketed condensation), so it satisfies the convention's purpose. (Whether the `kb/lhc/sources/...` link paths resolve from the note's location is a link-health question owned by the deterministic validator, out of scope here.)

## Bullet 4 — Competing positions represented with comparable interpretive care

**MET.**

LSAG's three-leg argument structure and the objectors' positions both receive structured, careful treatment. The plaintiffs' position is arguably handled with *more* interpretive care than a hostile summary would give it: the note refuses to merge two divergent second-hand framings of their mechanism ("differ in mechanism framing (fusion-driven planetary conversion vs. contact-conversion by a single seed particle)... both attributions are recorded here rather than merged", The objecting positions), and their cosmic-ray-timing counterargument is given its own attributed subsection. No loaded evaluative vocabulary appears in the note's own voice — "nasty combination" and "bits of doomsday" occur only inside quoted source text. Heading structure is symmetric: "The safety-review position" and "The objecting positions" sit at the same depth, and the Ord/Hillerbrand/Sandberg critique of the safety review gets its own section rather than being folded under either side. The safety-review position is not presented as the unmarked frame — the note explicitly withholds endorsement of whether the critique "lands on LSAG's specific argument" (Ord, Hillerbrand & Sandberg section).

## Bullet 5 — Preserves uncertainty and provenance boundaries

**MET.**

The note never upgrades a provenance layer. Paraphrase-layer material is kept unquoted and labeled ("snapshot §5 summary, paraphrase layer", The safety-review position); the one verbatim fragment inside a paraphrase-layer summary is marked at exactly that granularity ("verbatim quoted fragment within the snapshot's paraphrase-layer summary", The safety-review position). Second-hand reports name their intermediary in every case (the court, Alan Boyle/NBC News, the capturing agent's bracketed condensation). Attributed confidence stays with its holder — the Ord et al. probability revision "from <2×10⁻⁹/year to <10⁻¹²/year after correction" is presented as their claim about Tegmark & Bostrom's correction, itself flagged "second-hand as to Tegmark & Bostrom 2005, which this KB has not captured directly" (Ord, Hillerbrand & Sandberg section). The "Gaps in this map" section explicitly enumerates uncaptured sources and unread verbatim material rather than papering over them.

## Summary

All five Review bullets are MET. The note is correctly placed as a stance-neutral position map for the strangelet branch, titles topically, attributes every proposition, cites with locators and accurate grounding-layer markers into this case's sources only, treats competing positions with comparable care, and is unusually scrupulous about provenance boundaries.

## Result: PASS
