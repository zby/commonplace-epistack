---
review_job_id: 19
review_pair_id: 19
note_path: kb/eggs/notes/2015-dietary-guideline-cholesterol-reversal-and-its-limits.md
criterion_path: kb/eggs/notes/COLLECTION.md
model_partition: claude-opus-4.8
runner: claude-code
runner_model: claude-opus-4-8
runner_effort: high
result_kind: verdict
outcome: warn
completed_at: '2026-07-12T12:18:01+00:00'
---
### Summary

The note conforms to the collection's contract in its skeleton: the title ("The 2015 dropping of the dietary-cholesterol limit and how far each body went") is topical and asserts no verdict; every position is attributed to a named document (DGAC report, final 2015-2020 policy, AHA 2019 advisory); citations are consistently three-part (file link into `../sources/`, prose locator, grounding-layer marker), with paraphrase and second-hand layers explicitly and carefully marked — the egg-count guidance is flagged as second-hand-and-unverified rather than adopted. The three institutional voices are kept distinct and none is presented as the unmarked frame. What falls short of the `## Review` test is the second bullet: several synthesis sentences characterize the strength, standing, or relation of the positions in the note's own voice without being labelled as the note's own analytical observation. These are localized to the bolded interpretive sentences and the "What depends on what" bullets, so the note conforms overall but with specific conventions unmet.

### Findings

- WARN: Unlabelled own-voice evaluative gloss, section "The 2015 DGAC's evidence-chapter conclusion": "This is the most categorical of the three positions: no numeric limit, and no qualitative caution attached". Ranking the three positions by categoricalness is the note's own comparative evaluation; no cited passage performs that ranking, and the sentence is not marked as the note's own observation.
- WARN: Unlabelled own-voice normative gloss, same section: "**Where this conclusion sits matters to how it should be weighted.**" This tells the reader how to weight a source — an evaluation the DGAC report does not make about itself. The underlying locational facts are properly cited; the weighting instruction is the note's and is not labelled as such.
- WARN: Unlabelled own-voice evaluative gloss, section "The AHA 2019 advisory": "The AHA advisory gives the intervention/biomarker evidence more explicit weight than the DGAC passage captured in this collection does, but it also does not reject the final policy's pattern-based approach". This is exactly the "characterizes an argument's strength ... or fate" pattern the `## Review` bullet names; the cited abstract does not compare itself with the DGAC passage. (The adjacent sentence about the snapshot's own uncertainty *is* correctly marked as the capturing agent's assessment — the comparison is not.)
- WARN: Unlabelled own-voice interpretive gloss, "What depends on what": "The final policy's gap from the DGAC report is not a contradiction so much as a narrower, more cautious selection from what the DGAC offered". The "not X so much as Y" framing adjudicates the relation between two documents in the collection's voice; neither document says this about the other.
- WARN: Unlabelled own-voice gloss, "What depends on what": "an accepted intervention-study LDL link that functions as its own form of caution" (of the AHA). The advisory is not cited as characterizing its LDL conclusion as a form of caution; this is the note's reading.
- INFO: Borderline but acceptable: "**This is a partial adoption, and the gap is the load-bearing fact for this note.**" and "These are attributed to two different documents and must not be conflated" read as the note's own framing, but the "for this note" phrasing and the surrounding provenance-hygiene purpose come close to the required self-labelling. Tightening them alongside the findings above would remove the ambiguity.

### Suggested Revision

Mark the comparative/evaluative sentences as the note's own analytical observations (e.g. "This map's own observation, not a claim any of the three documents makes: ..."), or recast them as bare structural facts the sources do state (e.g. "the DGAC passage as captured attaches no qualitative caution; the final policy does") — replacing the strength- and fate-characterizing vocabulary ("most categorical", "matters to how it should be weighted", "gives ... more explicit weight", "not a contradiction so much as", "functions as its own form of caution").

## Result: WARN
