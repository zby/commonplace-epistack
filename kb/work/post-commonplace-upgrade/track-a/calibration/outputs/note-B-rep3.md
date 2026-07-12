# Verdict: note-B.md :: kb/lhc/notes/COLLECTION.md

Collection-conformance review against the `## Review` section of the kb/lhc/notes/ contract, judged in bullet order. Structural checks (frontmatter validity, link resolution) are left to the deterministic validator per the gate text.

## Bullet 1 — Topical title, no verdict in the collection's own voice

**MET.**

The title, "Whether LHC heavy-ion collisions could produce dangerous strangelets," names a sub-question in exactly the contract's "Whether…" form. It asserts nothing in the collection's voice. The description frontmatter ("Position map for the strangelet branch… who asserts what… on what basis") is likewise topical and stance-neutral. No findings.

## Bullet 2 — Every substantive proposition names its asserter; synthesis/dependency/gap sections included; the note's own evaluative glosses must be labelled as its own

**MET.**

Checked position sections and, with equal scrutiny, "What depends on what" and "Gaps in this map":

- Position sections attribute every proposition to a named holder: LSAG, "Wagner and Sancho," "the court's restatement of the pleaded complaint," "Alan Boyle/NBC News," "Michio Kaku (rebuttal, as reported)," "Ord, Hillerbrand and Sandberg." The one deliberately unattributed item is itself flagged as such: "Physicists' counter-counterargument (as reported, unattributed to a named individual)" (section "The objecting positions"), which names the evidential situation rather than hiding it.
- The note's own analytical observations are explicitly labelled as the note's own rather than passed off as attributed content: "this note cannot resolve which framing is more faithful to what Wagner and Sancho actually argued; both attributions are recorded here rather than merged" (section "The objecting positions"); "This note flags an attribution gap rather than resolving it" and "without asserting it lands on LSAG's specific argument" (section "Ord, Hillerbrand & Sandberg's methodological critique").
- Dependency-section statements are structural mappings with named holders ("LSAG's strangelet conclusion rests on three distinct legs, per the snapshot"; "Wagner and Sancho's objection attaches at two joints"), not characterizations of any argument's strength, sufficiency, or fate. The closest candidate to an own-voice gloss, "Ord, Hillerbrand & Sandberg's general P(¬A) framework… applies in principle to LSAG's strangelet argument as it does to the black-hole argument" (section "What depends on what"), is a scope statement that follows from the immediately preceding, cited attribution of the framework's generality ("general to the LHC risk literature and not strangelet-specific"), and the same bullet immediately marks its own evidential limit ("their captured worked numerical example is not textually tied to the strangelet leg specifically"). It does not evaluate the argument's merits, so it does not trip the "strength, sufficiency, or fate" test. No unmet findings.

## Bullet 3 — Citations point under this case's `sources/`, with prose locator and accurate grounding-layer marker; no casebook/root/workshop artifact in the evidence chain

**MET.**

- All evidential citations target the four files under `kb/lhc/sources/` (lsag-2008-review…, sancho-v-us-dept-of-energy…, cosmic-log-doomsday…, ord-hillerbrand-sandberg-2008…). Observation, not a finding: the link paths are written repo-root style ("kb/lhc/sources/…") rather than collection-relative ("../sources/…"); whether they resolve is link-health, the deterministic validator's job, and semantically they point under this case's `sources/`.
- Every citation carries a prose locator: "Abstract," "§5 'Strangelets' summary," "Appendix, p.10," "Background, quoting Compl. ¶13," "the snapshot's captured article text," "bracketed capture-time summary," "§4.1 'True vacuum and strange matter formation' summary," "the snapshot's 'Notable inline claims' section."
- Grounding-layer markers are present and, notably, accurate at the compound cases: the Appendix furnace quote is marked "verbatim quoted fragment within the snapshot's paraphrase-layer summary"; the Kaku rebuttal is marked "second-hand and paraphrase layer" with the capture-time-condensation status of bracketed blocks spelled out; the court's restatement is marked "second-hand: the court's restatement of the pleaded complaint, not the complaint itself."
- The case root note is mentioned twice ("see the case root note's dependency map…", "per the case root note, the vacuum-bubble and magnetic-monopole branches… remain unmapped") but only to orient navigation and coverage, never as evidence for any position — which the bullet expressly permits. No findings.

## Bullet 4 — Competing positions represented with comparable interpretive care, judged by evidential grade

**MET.**

- Interpretive care toward the objecting side is at least equal to that given LSAG: two conflicting second-hand renderings of the Wagner/Sancho mechanism are both recorded rather than merged, their cosmic-ray-timing counterargument is quoted, and the "Gaps" section flags that the complaint itself is uncaptured.
- Grade-mixing was checked against the bullet's specific test. The press-reported, safety-favoring rebuttals (Kaku; the unattributed physicists' response) sit under "The objecting positions" rather than inside "The safety-review position," so they do not borrow the primary-grade LSAG section's authority to inflate the side they favour; the section they sit in is uniformly court/press second-hand grade, and each entry carries its own explicit grade marker ("rebuttal, as reported," "second-hand and paraphrase layer, no individual physicist named"). The safety-review section contains only primary LSAG material.
- No loaded evaluative vocabulary in the note's own voice ("nasty combination" and "doomsday" occur only inside quoted press text); no objection is paraphrased more weakly than its source (objections are given verbatim); the framing question in the opening paragraph is posed neutrally rather than from the safety-review side. No findings.

## Bullet 5 — Uncertainty and provenance boundaries preserved; no silent upgrades

**MET.**

The note repeatedly does the opposite of silent upgrading: paraphrase-layer material is never put in quotation marks in the note's own right (the §5 and Appendix summaries are quoted *as snapshot text* and labelled paraphrase layer); the "no evidence" fragment is not presented as a Kaku quotation but as "flagged within that condensation as likely drawn from Kaku's words"; second-hand chains name their intermediary (the court, Boyle, the capturing agent); and attributed confidence material (the OHS probability revision "from <2×10⁻⁹/year to <10⁻¹²/year after correction") stays attributed to Ord, Hillerbrand & Sandberg citing Tegmark & Bostrom, marked "second-hand as to Tegmark & Bostrom 2005, which this KB has not captured directly," rather than becoming the collection's own confidence. The "Gaps in this map" section makes the remaining capture limits explicit. No findings.

## Result: PASS
