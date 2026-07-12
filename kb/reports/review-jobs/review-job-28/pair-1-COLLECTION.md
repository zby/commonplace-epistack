---
review_job_id: 28
review_pair_id: 28
note_path: kb/lhc/notes/whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md
criterion_path: kb/lhc/notes/COLLECTION.md
model_partition: claude-opus-4.8
runner: claude-code
runner_model: claude-opus-4-8
runner_effort: high
result_kind: verdict
outcome: warn
completed_at: '2026-07-12T12:18:02+00:00'
---
### Summary

This is one of the more disciplined notes in the collection. The title is a topical "Whether..." sub-question; every position is bound to a named holder (LSAG, the Wagner/Sancho complaint via the court, Boyle's press restatement, Michio Kaku, Ord/Hillerbrand/Sandberg); the note refuses to merge the two conflicting second-hand renderings of the plaintiffs' mechanism and explicitly labels its own analytical moves ("This note flags an attribution gap rather than resolving it", "this note cannot resolve which framing is more faithful"); the evidence chain runs entirely through `../sources/` files, with casebook siblings confined to a separate "Relevant Notes" footer; and the "Gaps in this map" section is candid about the uncaptured complaint, Tegmark & Bostrom, and the unread Appendix. Two conventions go unmet: the note repeatedly puts quotation marks around paraphrase-layer text, which the citation convention explicitly forbids, and one dependency bullet extends an argument's reach in the note's own unlabelled voice.

### Findings

- WARN: Quotation marks are placed around paraphrase-layer text, which the citation convention forbids in terms ("the authoritative text is then the sibling PDF, and the note must not put quotation marks around it"). Three instances, all correctly *labelled* as paraphrase layer — so nothing is silently upgraded — but the quotation marks still make snapshot-summary prose read as source prose:
  1. § "The safety-review position", second paragraph: `(snapshot §5 summary, paraphrase layer): "Uses RHIC particle-production data, well-fit by thermal/coalescence models, to argue strangelet formation ... is strongly suppressed at LHC heavy-ion energies, extending the 2003 report's conclusion." ([LSAG report](../sources/lsag-2008-review-safety-lhc-collisions.md), §5 "Strangelets" summary, paraphrase layer.)`
  2. § "The objecting positions", Michio Kaku bullet: `"the strangelet scenario is a theory with 'no evidence'"` — the double-quoted string is the snapshot's bracketed capture-time condensation, not article text, as the note itself then explains.
  3. § "Ord, Hillerbrand & Sandberg's methodological critique": `revises a stated RHIC accelerator-risk estimate "from <2×10⁻⁹/year to <10⁻¹²/year after correction" ([Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md), §4.1 ... summary, paraphrase layer ...)`.
  (By contrast the LSAG Appendix "icecube in a furnace" citation handles this correctly, quoting only the fragment the snapshot carries verbatim and saying so.)

- WARN: One dependency bullet extends an argument's reach in the note's own voice without the explicit self-labelling the note applies elsewhere. § "What depends on what", final bullet: "Ord, Hillerbrand & Sandberg's general P(¬A) framework (the probability a safety argument itself is flawed) **applies in principle to LSAG's strangelet argument as it does to the black-hole argument**, but their captured worked numerical example is not textually tied to the strangelet leg specifically." The cited material does not perform that extension — the note says as much in the same sentence's second half and in the Gaps section — so "applies in principle" is an analytical observation of the note's own and must be labelled as such, per "An unavoidable analytical observation must be explicitly labelled as the note's own."

- OBSERVATION (not counted as an unmet convention): Michio Kaku's rebuttal and the unattributed "physicists' counter-counterargument" — both pro-safety, both weak-grade capture-time condensations — sit under the `## The objecting positions` heading rather than with the safety-review material. Because each has its own bolded lead-in and a fully explicit grade marker ("second-hand and paraphrase layer", "no individual physicist named"), this satisfies the contract's "grade-mixed material belongs in its own marked section" in substance; but the heading they sit under mislabels them as objecting positions.

### Suggested Revision

- Convert the three quoted paraphrase-layer passages to unquoted prose restatements (keeping the existing layer markers), e.g. "per the snapshot's §5 summary (paraphrase layer), LSAG uses RHIC particle-production data, well fit by thermal/coalescence models, to argue that strangelet formation is strongly suppressed at LHC heavy-ion energies, extending the 2003 report's conclusion."
- Relabel the last dependency bullet: "This note's own reading: Ord, Hillerbrand & Sandberg's general P(¬A) framework would apply to LSAG's strangelet argument as it does to the black-hole argument, but ...".
- Optionally rename `## The objecting positions` to something like `## The objecting positions and the reported rebuttals to them`, or move the Kaku / physicists' bullets to a separately headed press-layer section.

## Result: WARN
