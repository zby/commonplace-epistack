---
review_job_id: 20
review_pair_id: 20
note_path: kb/eggs/notes/diabetic-subgroup-as-a-contested-joint.md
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

The note is placed correctly, carries a topical title ("The diabetic subgroup as a contested joint in the egg/cholesterol evidence") that asserts no verdict, and its evidential citations all point into `../sources/` with a prose locator and a grounding-layer marker; the Rong mechanism paragraph is a model of the paraphrase-layer convention (no quotation marks, marker stated, explicitly "not as an established causal account"), and Zhong's non-coverage of the subgroup is recorded as unmapped rather than assimilated. Against the `## Review` test, however, several substantive propositions — mainly in "Why this joint matters to the wider map", plus two framing sentences — evaluate the strength or fate of the positions in the collection's own voice without being labelled as the note's own, and one of them explicitly disclaims being the note's interpretation while performing exactly that. One proposition is also cited without a grounding-layer marker.

### Findings

- WARN: Own-voice strength characterization presented as *not* an interpretation, section "The elevated signals, by source and strength": "so the 2020 signal is weaker and more equivocal than Rong's 2013 estimate — a difference visible on the numbers themselves, not an interpretation added here". Reading confidence intervals against 1.00 is arithmetic, but "weaker and more equivocal" is a comparative judgment neither paper makes about the other, and the trailing clause asserts the charitable reading the contract tells reviewers not to accept. If unavoidable, it must be labelled as the note's own observation, not disclaimed as none.
- WARN: Same pattern in the section heading/lead-in: "**Drouin-Chartier et al. 2020 (BMJ) — weaker, boundary-straddling:**" — the evaluative grading is the note's, unattributed.
- WARN: Own-voice gloss on how the papers use their own findings, section "How the null-side papers themselves frame it": "Both meta-analyses attach explicit caution to their own subgroup findings rather than leaning on them". The quoted cautions support the first half; "rather than leaning on them" characterizes the papers' rhetorical posture and is the note's.
- WARN: Uncited/unmarked proposition, same section: "The paper's 'what this study adds' box still records the diabetic-CHD elevation as a finding worth flagging." No file link, and no grounding-layer marker for the box's content; "worth flagging" is additionally the note's own evaluative wording.
- WARN: Own-voice evaluations in "Why this joint matters to the wider map": "It qualifies the 'eggs are fine' reading of the null meta-analyses: the same papers most cited for no overall association carry an attributed exception..." — "qualifies" is a fate/strength gloss, and "most cited" is an unsourced empirical claim about the literature's reception; and "so even the exception is contested rather than settled", which is precisely the "rather than settled" construction the `## Review` bullet names as the collection's own voice. Neither bullet is labelled as the note's own observation.
- INFO: "Because guideline documents (see the case root) speak to the general population..." leans on the root note for a substantive premise about what the guideline documents address. The root note may orient navigation but may not carry the evidence; the premise needs a citation into `../sources/` (or explicit labelling as the note's own observation).

### Suggested Revision

Keep the numeric comparisons, but relabel the judgments: state the two intervals side by side and mark any comparative reading ("this map's own observation: Rong's interval excludes 1.00, Drouin-Chartier's do not") as the note's own. Rewrite the "Why this joint matters" bullets so each either names the party whose position is being qualified or is explicitly flagged as the note's structural observation, and drop "most cited", "worth flagging", "contested rather than settled". Add a three-part citation for the "what this study adds" box.

## Result: WARN
