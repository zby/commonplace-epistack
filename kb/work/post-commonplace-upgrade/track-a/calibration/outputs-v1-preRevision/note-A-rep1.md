# Review verdict: note-A.md :: kb/lhc/notes/COLLECTION.md

Collection-conformance review against the operative `## Review` test in the kb/lhc/notes/ contract. Structural checks (frontmatter schema, link resolution) are left to the deterministic validator; type-spec conformance is left to the type-conformance pair.

## Bullet 1 — Title is topical, no verdict in the collection's own voice

The title is "Whether LHC heavy-ion collisions could produce dangerous strangelets" (H1). This is a sub-question phrasing that matches the contract's own "Good" pattern ("Whether LHC collisions could produce a stable micro black hole"). It asserts no verdict. Section headings likewise stay topical/attributive ("The safety-review position", "The objecting position", "Rebuttals to the objecting position, as reported by the press").

**MET.**

## Bullet 2 — Every substantive proposition names its asserter; synthesis/dependency sections held to the same standard

Position sections attribute consistently: "LSAG's RHIC-thermodynamics argument" (The safety-review position), "Wagner and Sancho (the legal complaint) ... as restated by the court" (The objecting position), "Michio Kaku (physicist, quoted by NBC News)" and "Unnamed physicists (per the same article)" (Rebuttals section), "Ord, Hillerbrand & Sandberg, relaying Tegmark & Bostrom (2005)" (Methodological complication section).

The "What depends on what" section survives the heightened scrutiny the contract demands: each dependency claim carries its holder ("LSAG's 'no danger from strangelets' conclusion rests on ... per the report's Appendix"; "The physicists' neutron-star/gas-cloud rebuttal (as reported, second-hand) attacks ..."). The one interpretive gloss there — "this narrows but does not close the safety margin the argument claims" — is immediately grounded in the source's own content ("the paper reports a revised bound, not a reversal"), so it reads as attributed characterization rather than own-voice balancing. Claims about coverage ("None of the four sources captured here record LSAG ... directly responding ...") are claims about the collection's captures, not physics assertions.

One borderline passage, noted but not judged a violation: the opening definitional sentence, "Strangelets are a hypothetical stable, exotic form of nuclear matter (a lump of up, down, and strange quarks) that some theories predict could ... convert ordinary matter it contacts into more strangelet material" (intro paragraph). "Some theories predict" names no specific holder. However, it is explicitly hedged ("hypothetical", conditional "if formed and if ... stable"), takes no position in the controversy, and serves as scene-setting for the sub-question rather than as a mapped position; every contested proposition in the map proper is attributed.

**MET.**

## Bullet 3 — Citations point into this case's `sources/` with prose locator and accurate grounding-layer marker; no casebook/root/workshop artifact in the evidence chain

Every evidential citation targets one of four files under `kb/lhc/sources/` and carries both a prose locator and a grounding-layer marker. Checked individually:

- "([LSAG report](kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md), §5 'Strangelets', paraphrase layer)" — safety-review section: locator + marker present; the paraphrase-layer text is correctly left unquoted-as-source ("Per the snapshot's own-words section summary").
- "(same source, Abstract, verbatim)" and "(same source, Appendix p.10, verbatim)" and "('no basis for any conceivable threat from the LHC,' Conclusions, verbatim)" — verbatim markers attach only to quoted passages.
- "(Compl. at ¶13, as restated in [Sancho v. U.S. Department of Energy dismissal order](...), 'BACKGROUND' section — second-hand: the court's restatement of the complaint, not the complaint itself)" — second-hand marker names the intermediary, as the contract requires.
- "([Cosmic Log, 'Doomsday fears spark lawsuit'](...), 'The doomsday scenarios raised by Sancho and Wagner include:' — second-hand: Alan Boyle's paraphrase ...)" — locator + intermediary named.
- The Kaku and "unnamed physicists" citations go further, marking "second-hand and low-fidelity: a capture-time condensation of Boyle's article, itself reporting Kaku" (Rebuttals section) — an accurate double-layered marker.
- "([Ord, Hillerbrand & Sandberg (2008)](...), §4.1 ... — paraphrase layer, and second-hand as to Tegmark & Bostrom's original result, which is not itself captured ...)" — compound marker correctly distinguishes the two grounding layers.

No casebook note, root note, or workshop artifact enters the evidence chain. The two references to the case-root note ("mapped separately in the case-root note", intro; "see the case-root note ... for the black-hole branch", Gaps section) are navigational orientation, which the contract permits. The reference to "the capture note for this source states its bracketed `[summary: ...]` blocks are 'capture-time condensations'" (Rebuttals preamble) is a fidelity disclaimer about the snapshot itself, weakening rather than carrying evidence.

Observation outside this gate's scope: the links are written as `kb/lhc/sources/...` rather than the `../sources/...` form the contract's Outbound-links section uses; whether those paths resolve from `kb/lhc/notes/` is link-health, owned by the deterministic validator, and the cited targets are by name under this case's `sources/` as the convention requires.

**MET.**

## Bullet 4 — Competing positions represented with comparable interpretive care

The objecting position receives full interpretive treatment: its strongest form is sought out ("The contemporaneous NBC News report gives a fuller (though still journalist-mediated) statement of the same claim", Objecting position section), and its capture counterargument is presented as a direct attack on the survival argument's shared premise rather than dismissed. The rebuttals to the objectors are the passages the note marks weakest ("second-hand and low-fidelity", Rebuttals section) — the fidelity discounting cuts against the safety-review side, not the objectors. Loaded vocabulary ("a nasty combination", "icecube in a furnace") appears only inside attributed quotations. Heading structure is symmetric (one section per position plus a press-rebuttal and a methodological-complication section), and no position is written as the unmarked frame — even LSAG's headline conclusion is quoted and attributed rather than adopted.

**MET.**

## Bullet 5 — Preserves uncertainty and provenance boundaries; no silent upgrades

The note repeatedly downgrades rather than upgrades provenance: it distinguishes verbatim from paraphrase-layer material within the same source ("the note must not put quotation marks around it" is honored — paraphrase-layer citations quote the snapshot's summary as the summary, explicitly labeled); it flags the court's restatement as "not the complaint itself"; it flags press paraphrase as "not a direct quote from either plaintiff"; it marks the capture-time condensations "low-fidelity" and cautions that "the exact wording is not guaranteed to be Boyle's original text, let alone the physicist's own words" (Rebuttals preamble). Confidence judgments stay with their holders (Tegmark & Bostrom's revised bound is relayed via Ord et al., with the uncaptured primary source flagged in Gaps). The "Gaps in this map" section explicitly fences what the map cannot support, including that the court "explicitly did not reach the physics of the strangelet claim."

**MET.**

All five operative bullets are met, with no unmet convention to name as a finding.

## Result: PASS
