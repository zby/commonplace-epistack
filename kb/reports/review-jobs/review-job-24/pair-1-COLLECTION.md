---
review_job_id: 24
review_pair_id: 24
note_path: kb/lhc/notes/ord-hillerbrand-sandberg-argument-reliability-critique.md
criterion_path: kb/lhc/notes/COLLECTION.md
model_partition: claude-opus-4.8
runner: claude-code
runner_model: claude-opus-4-8
runner_effort: high
result_kind: verdict
outcome: warn
completed_at: '2026-07-12T12:18:01+00:00'
---
### Summary
This is a strong casebook note: the title is topical and names its position holders, every substantive proposition is attributed ("the paper", "they", "per the snapshot's Section N paraphrase"), the paper's explicit non-conclusion is preserved rather than sharpened into an anti-LHC verdict, the gaps section is unusually honest about which propositions rest only on the snapshot's paraphrase layer, and all outbound links stay inside the case namespace (`../sources/` plus two sibling casebook notes, correctly filed under "Related in this collection" rather than in the evidence chain). Two conventions go unmet: quotation marks are placed around material the note itself marks as paraphrase-layer, which the contract forbids explicitly; and one analytical inference in the "Methodological framing" section is the note's own but is presented as evidence that the framing is the paper's. Both are local and correctable, so the note conforms overall. Verdict: WARN.

### Findings
- WARN: Quotation marks around paraphrase-layer material — the contract's citation rule states of the paraphrase layer that "the authoritative text is then the sibling PDF, and the note must not put quotation marks around it", and the Review section bars upgrading a paraphrase to a quotation. Section "The paper's characterization of Giddings & Mangano's argument structure": `it calls it "a good example of how risks can be more effectively bounded through multiple sub-arguments," decomposing it into three legs ... (Ord, Hillerbrand & Sandberg §4.2, per-section paraphrase; no verbatim passage for this characterization was available in the snapshot)`. The note is admirably explicit that no verbatim passage exists, which makes the quotation marks around a fifteen-word phrase all the more contradictory: as written, a reader would take those to be the authors' exact words. Same defect, smaller scale, in "The LHC-specific application": `they argue that for the LHC risk to be "worth bearing" even at a lenient threshold of 1000 expected deaths` sits under a `(Section 4, per-section paraphrase)` grounding marker — and the verbatim block four lines below in fact reads "worth taking", confirming the quoted phrase is not the source's wording.
- WARN: Unlabelled analytical inference in the note's own voice, inside the section that denies making one. Section "Methodological framing, attributed to the paper itself": `...which it answers by pointing to the absence of a comparable catastrophic mechanism in those cases — a move that only makes sense if the paper understands its own contribution as about argument structure, not about disputing any specific physics calculation.` The "only makes sense if" reasoning is the note's inference about what the paper's rhetorical move implies, not something the cited §5 paraphrase performs; yet it is deployed as support for the sentence "This framing is not this note's own characterization". The contract permits an unavoidable analytical observation only when "explicitly labelled as the note's own".
- Observation (not counted as an unmet convention): the footer lists Giddings & Mangano (2008) and LSAG (2008) under "Sources:" with `evidence:` labels, but no proposition in the body carries a source-span citation into either file — everything about G&M's A1/A2/A3 structure is cited to Ord/Hillerbrand/Sandberg §4.2. They are functioning as background/navigation, not as evidence. Relabelling them (e.g. `background:`) would keep the evidence chain honest. Not counted as an unmet convention, since both targets are legitimately under this case's `sources/`.

### Suggested Revision
- Strip the quotation marks from the §4.2 characterization and render it as reported speech ("the paper calls the Giddings & Mangano argument a good example of bounding risk through multiple sub-arguments — §4.2, paraphrase layer; no verbatim passage in the snapshot"), and likewise replace `"worth bearing"` with unquoted paraphrase (or quote "worth taking" from the verbatim layer).
- Either drop the "a move that only makes sense if..." clause or label it explicitly, e.g. "(this note's inference from the §5 paraphrase, not a statement the paper makes)".

## Result: WARN
