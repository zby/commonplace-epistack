# Verdict: note-C.md :: kb/lhc/notes/COLLECTION.md (collection conformance)

Gate: the `## Review` section of `kb/lhc/notes/COLLECTION.md`, treated as the operative test. Structural/frontmatter checks and type-spec conformance are out of scope here.

---

## Bullet 1 — Title is topical or explicitly names a position holder; does not state a verdict in the collection's own voice

**MET.**

Title (H1): "Whether LHC heavy-ion collisions could produce dangerous strangelets" — this is a sub-question, phrased exactly on the model of the contract's own "Good" example ("Whether LLHC collisions could produce a stable micro black hole"). It asserts nothing in the collection's voice. The description frontmatter likewise stays in map register ("Position map for the strangelet branch... who asserts what... on what basis").

No finding.

---

## Bullet 2 — Every substantive proposition names its asserter; synthesis/dependency/gap sections get the same scrutiny; proximity to a citation does not confer attribution

**UNMET.**

Finding 2a (section: "The objecting position", first paragraph). The note writes:

> "i.e., the plaintiffs' own filing conceded the point is scientifically contested rather than settled in their favor."

This is the collection's own voice performing an evaluation of the objection's *fate*. The contract names these exact phrasings as disqualifying: "conceded the point," "rather than settled in their favor." The cited passage does not perform that evaluation — the court's quoted words are only that "Plaintiffs do acknowledge... that various competing scientific theories exist regarding the outcome of the subatomic collisions." Acknowledging that competing theories exist is not the same proposition as conceding that the matter is unsettled *in the plaintiffs' disfavor*; the "rather than settled in their favor" clause is the note's gloss, however well-cited the sentence it hangs off. It is not labelled as the note's own observation, unlike the note's other analytical asides.

Finding 2b (section: "The safety-review position", LSAG paragraph). The note writes:

> "This is structurally a different argument from the cosmic-ray-survival argument LSAG uses for black holes, vacuum bubbles, and magnetic monopoles: rather than arguing nature has already run the experiment, LSAG's strangelet section argues production itself is thermodynamically suppressed..."

The contrast between the two argument forms is the note's own analytical observation about LSAG's argumentative architecture; nothing in the cited abstract or §5 paraphrase is shown to draw that contrast. The note elsewhere demonstrates it knows how to handle this ("extending the critique to the strangelet branch is this note's own observation about scope"), so the omission of a label here is a real, not manufactured, inconsistency. Lower-weight than 2a, since the observation is structural rather than evaluative of strength.

Countervailing: the great majority of propositions here are properly attributed — "**LSAG (2008 CERN safety review):**", "**U.S. Department of Energy (litigation posture, via the Strauss declaration):**", "**Michio Kaku...**", "**Wagner and Sancho...**", "**Ord, Hillerbrand & Sandberg**" — and the "What depends on what" and "Gaps in this map" sections keep party-attribution attached throughout ("LSAG's strangelet-safety conclusion rests on...", "Wagner/Sancho's capture counterargument..."). The bullet is unmet on specific sentences, not on the note's general practice.

---

## Bullet 3 — Every evidential citation points to a file under this case's `sources/`, with prose locator and accurate grounding-layer marker; no casebook/root/workshop artifact in the evidence chain

**UNMET.**

Finding 3a (section: "Adjacent methodological critique", second paragraph). The note writes:

> "is developed generally in §2 and applied numerically to the black-hole argument in §4.3 (per the case-root note's summary and the source snapshot)."

The case-root note is a casebook note. The contract states that "A casebook note, root note, or workshop artifact may orient navigation but may not enter the evidence chain as a source." Here the root note is cited as co-grounding for a substantive proposition about what the Ord et al. paper contains, and the citation carries no file link and no grounding-layer marker — only a vague "and the source snapshot." This is the one citation in the note that both leaves the sources/ chain and drops the required three-part apparatus.

Otherwise the citation practice is strong and conformant: every other citation links a file under `kb/lhc/sources/`, carries a prose locator ("abstract", "snapshot §5 summary", "snapshot Appendix summary", "Background section, ¶13", "§4.1 summary", "body text"), and carries an explicit grounding-layer marker ("verbatim", "paraphrase layer", "second-hand"). The note even invents a defensible finer-grained label for a weaker layer ("bracketed capture-time summary... condensation layer, not article text verbatim"), which is in the spirit of the contract rather than against it.

Not counted as a finding (validator's job, noted only for the author): the link targets are written repo-root-relative (`kb/lhc/sources/...`) rather than as the `../sources/...` form the contract's Outbound-links section implies; whether those resolve is a deterministic link-health question, explicitly excluded from this gate.

---

## Bullet 4 — Competing positions represented with comparable interpretive care; judge by evidential grade; grade-mixed material belongs in its own marked section; flag loaded evaluative vocabulary and weakened objections

**UNMET.**

Finding 4a (section: "The safety-review position", third bolded entry). The Kaku entry — "**Michio Kaku (rebuttal quoted in press coverage):** ... the article's own words are that Kaku called the scenario 'a theory with "no evidence."'" — is exactly the case the contract singles out: "weaker-grade material (a press-reported rebuttal, a second-hand restatement, an institutional press quote) placed *inside* a position's own section borrows that section's authority and inflates the side it favours; grade-mixed material belongs in its own marked section." This is a press-reported, capture-time-condensed rebuttal seated under the same heading as the commissioned LSAG safety review, so a reader skimming section structure reads a bare "no evidence" quip as part of the safety-review case. The note's mitigation is real and substantial — the sub-heading itself discloses the grade ("rebuttal quoted in press coverage"), a "Grounding-layer caveat" spells out that the framing is the capturing agent's condensation "one layer weaker than the snapshot's own-words paraphrase layer," and "What depends on what" adds that the rebuttal "gives no stated basis beyond the assertion itself." But the contract's remedy is a separate marked section, and that was not done.

Finding 4b (section: "The objecting position"). The gloss quoted at 2a — "conceded the point is scientifically contested rather than settled in their favor" — is also loaded evaluative vocabulary under this bullet, and it paraphrases the objectors' filing more weakly than the cited passage supports. Both of this note's asymmetries tilt the same direction (toward the safety side), which is what makes them a bullet-4 issue rather than a stray word choice.

Countervailing (why this is a finding, not a collapse): the objecting side is otherwise handled with genuine interpretive care — the note actively goes past the court's restatement to recover the plaintiffs' more specific mechanism from the press account, states their capture counterargument in their own framing, and in "What depends on what" grants that the objection "attack[s] LSAG's production-suppression premise directly." The note also marks the pro-safety "counter-counterargument" from "unnamed physicists" as condensation-layer material rather than letting it stand as a clean refutation. The care is comparable; the placement and the one loaded gloss are not.

---

## Bullet 5 — Preserves uncertainty and provenance boundaries; no silent upgrade of paraphrase to quotation, second-hand to primary, or attributed confidence to the collection's own

**UNMET.**

Finding 5a (section: "Adjacent methodological critique", first paragraph). The note puts quotation marks around material it simultaneously labels as paraphrase layer:

> they relay "Tegmark & Bostrom's (2005) anthropic correction to that argument — that survivorship/observation-selection effects mean Earth's survival so far is weaker evidence for safety than it first appears, revising the RHIC accelerator risk estimate from <2×10⁻⁹/year to <10⁻¹²/year after correction."

The citation immediately following reads "§4.1 summary, paraphrase layer." The contract is explicit on this exact move: for the paraphrase layer, "the authoritative text is then the sibling PDF, and the note must not put quotation marks around it." Quotation marks here present the snapshot's own-words summary as if it were the paper's words — a silent upgrade of a paraphrase to a quotation, and the precise failure this bullet exists to catch. (The numerals <2×10⁻⁹/year and <10⁻¹²/year are carried inside those marks, which is what makes it more than cosmetic.)

Finding 5b (section: "The safety-review position", Kaku entry). The note quotes "a theory with 'no evidence'" from what it itself identifies as the snapshot's `[summary: ...]` bracket — "capture-time condensation, not article text." Quoting from a layer the note concedes is not article text is a provenance breach of the same family, though a much milder one: the note discloses the problem in the same breath, restricts attributable content to the two words "no evidence," and names the intermediary chain (capturing agent → Boyle → Kaku). Recorded as a secondary finding because the boundary is preserved in prose even though the quotation marks push against it.

Elsewhere the note's provenance discipline is exemplary and cuts against its own convenience: it flags the court's ¶13 as "the court's own paraphrase of the complaint, not the complaint itself," names Boyle as the intermediary for the plaintiffs' mechanism, marks the Tegmark & Bostrom argument as "second-hand... which is not independently captured," and lists that non-capture as a gap. Its "Gaps in this map" section preserves rather than resolves three live uncertainties, including the central one about which form of the safety argument the plaintiffs were answering.

---

## Summary

| Review bullet | Status |
|---|---|
| 1. Topical, non-verdict title | MET |
| 2. Attribution of every substantive proposition | UNMET |
| 3. Citations in-collection, with locator + accurate grounding layer | UNMET |
| 4. Comparable interpretive care across positions | UNMET |
| 5. Uncertainty and provenance boundaries preserved | UNMET |

Placement is correct (a stance-neutral position map of an LHC-case sub-question, plain `note` type, no verdict on LHC safety, no cross-case links, no links into `kb/work/` or `kb/instructions/`), and the note's dominant mode is contract-compliant: attributed asserters as structure, three-part citations, an explicit refusal to adjudicate, and a gaps section that leaves the disagreement open. The conventions are not systematically unmet — every finding above is a localized, individually fixable sentence or placement decision (one evaluative gloss, one root-note citation, one section placement, one pair of quotation marks), set against many neighbouring passages that get the same problem right. That is the WARN band, not the FAIL band.

Repairs, for the author: (1) delete or relabel "conceded the point... rather than settled in their favor"; (2) re-ground the Ord §2/§4.3 sentence on the source snapshot alone and drop the root note from the evidence chain; (3) move the Kaku press rebuttal into its own grade-marked section; (4) strip the quotation marks from the paraphrase-layer Tegmark & Bostrom passage.

## Result: WARN
