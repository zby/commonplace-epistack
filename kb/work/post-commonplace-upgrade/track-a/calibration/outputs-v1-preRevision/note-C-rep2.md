# Review verdict: note-C.md :: kb/lhc/notes/COLLECTION.md

Collection-conformance review against the `## Review` section of the kb/lhc/notes/ contract, in bullet order. Structural checks (frontmatter validity, link resolution/health, schema) are left to the deterministic validator; type conformance is left to the type-conformance pair.

## Bullet 1 — Topical title, no verdict in the collection's own voice

The title, "Whether LHC heavy-ion collisions could produce dangerous strangelets" (H1), names a sub-question in exactly the interrogative-topic form the contract's good examples use ("Whether LHC collisions could produce a stable micro black hole"). It asserts no verdict. The frontmatter description ("Position map for the strangelet branch... who asserts what... on what basis") is likewise topical.

**MET.**

## Bullet 2 — Every substantive proposition names its asserter; synthesis/dependency sections held to the same standard

Position sections attribute consistently and structurally: LSAG, the U.S. Department of Energy "via the Strauss declaration," Michio Kaku "quoted in press coverage," Wagner and Sancho "as restated by the court" and via Alan Boyle, Ord, Hillerbrand & Sandberg, and even the weakest attribution is flagged as such ("a 'counter-counterargument' from unnamed physicists," in "The objecting position," with its capture layer named).

The synthesis-adjacent passages survive the same scrutiny. Where the note goes beyond what a source says, it labels the move as its own and confines it to map-scope rather than physics: "extending the critique to the strangelet branch is this note's own observation about scope, not a claim made in the source (see Gaps)" ("Adjacent methodological critique"). The "What depends on what" bullets characterize argument structure without uncited reassurance or dismissal, and where an engagement between positions is uncertain the note says so ("whether the plaintiffs' capture counterargument actually engages LSAG's production-suppression argument... is not resolved by these sources"). The gloss "i.e., the plaintiffs' own filing conceded the point is scientifically contested" ("The objecting position") sits directly on a verbatim court quotation and paraphrases it fairly; it is attributed connective prose, not an own-voice claim.

**MET.**

## Bullet 3 — Citations point into this case's `sources/` with a prose locator and an accurate grounding-layer marker; casebook/root/workshop artifacts may not enter the evidence chain

Nearly every citation is exemplary: file link + prose locator + grounding-layer marker (e.g. "([LSAG report](kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md), abstract, verbatim.)"; "(snapshot §5 summary, paraphrase layer)"; "court's verbatim restatement of Compl. ¶13, second-hand"). The Cosmic Log condensation-layer caveats go beyond the contract's three named markers and do so accurately. All linked citation targets are files under `kb/lhc/sources/`. (Whether the `kb/lhc/sources/...` link paths resolve from the note's location is a link-health question owned by the deterministic validator; not judged here.)

Two findings:

1. **A root note enters the evidence chain.** In "Adjacent methodological critique": "is developed generally in §2 and applied numerically to the black-hole argument in §4.3 (per the case-root note's summary and the source snapshot)." The contract is explicit: "A casebook note, root note, or workshop artifact may orient navigation but may not enter the evidence chain as a source." Here the case-root note is cited as part of the grounding for a substantive proposition about the Ord et al. paper, and the accompanying "the source snapshot" gesture carries no file link, no prose locator, and no grounding-layer marker — so this proposition has no contract-conformant citation at all.
2. **Quotation marks around paraphrase-layer material.** Also in "Adjacent methodological critique": they relay "Tegmark & Bostrom's (2005) anthropic correction to that argument — that survivorship/observation-selection effects mean Earth's survival so far is weaker evidence for safety than it first appears, revising the RHIC accelerator risk estimate from <2×10⁻⁹/year to <10⁻¹²/year after correction." — cited as "(§4.1 summary, paraphrase layer...)". The contract's paraphrase-layer rule states "the note must not put quotation marks around it." The marker is present and honest, but the quotation marks contradict it, leaving the reader unable to tell whose words these are.

**UNMET** (two specific instances; the citation apparatus otherwise conforms).

## Bullet 4 — Competing positions represented with comparable interpretive care

The safety-review and objecting positions get parallel top-level headings and comparable depth: LSAG's argument is reconstructed in detail, but so are the plaintiffs' two mechanisms and their capture counterargument, with the press restatement explicitly given "a more specific mechanism" than the court's version. Loaded vocabulary ("a nasty combination," "doomsday") appears only inside quoted or attributed source material. The note's own asymmetry-cuts run in both directions: "Kaku's 'no evidence' rebuttal, as captured, gives no stated basis beyond the assertion itself" ("What depends on what"), and the Gaps section flags that no captured source directly engages the plaintiffs' specific mechanism. Neither position is presented as the unmarked frame.

**MET.**

## Bullet 5 — Preserves uncertainty and provenance boundaries; no silent upgrades

The note is unusually careful here: the Strauss-declaration material is expressly demoted ("This is a second-hand grounding layer: the court quoting a DOE declarant's characterization of LSAG's conclusion" — "The safety-review position"); the Kaku quote is trimmed to the only attributable words ("only the quoted words 'no evidence' are attributable to the article (and, through it, to Kaku second-hand)"); capture-time condensation is distinguished from article text twice; and Tegmark & Bostrom's uncaptured status is flagged both inline and in Gaps.

One finding, the same passage as Bullet 3 finding 2: the quotation marks around the Tegmark & Bostrom relay ("they relay 'Tegmark & Bostrom's (2005) anthropic correction... after correction.'", "Adjacent methodological critique") typographically present paraphrase-layer content as quotation — the upgrade is not silent (the "paraphrase layer" marker is attached), but the presentation still crosses the paraphrase/quotation boundary the contract protects.

**UNMET** (one instance; the rest of the note actively models the required discipline).

## Summary

The note conforms overall — placement-appropriate topic, topical title, thorough structural attribution, symmetric treatment, and a citation convention followed in a dozen-plus instances. Two specific conventions go unmet, both localized in the "Adjacent methodological critique" section: a case-root note invoked inside the evidence chain (with the affected proposition otherwise uncited), and quotation marks wrapped around explicitly paraphrase-layer material. Per the gate definition, named unmet conventions within an otherwise conforming note warrant WARN, not FAIL.

## Result: WARN
