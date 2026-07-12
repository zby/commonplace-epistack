---
review_job_id: 21
review_pair_id: 21
note_path: kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md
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

As a root position map this note does most of what the collection contract asks: the title is a topical "whether" question, each institutional and epidemiological position is attached to a named document, the Drouin-Chartier rebuttal of Zhong is explicitly marked as "the paper's own attributed characterization of Zhong, not this note's assessment", the funding critique and the critic's own advocacy disclosure are placed side by side with adjudication declared out of scope, and the abstract-only/second-hand status of the AHA egg-count line is flagged both in-place and in Gaps. The failures are concentrated in the synthesis layer: "What depends on what" carries uncited own-voice claims, including one that appears to contradict the note's own quoted DGAC text; one proposition in the diabetic-subgroup section carries no citation at all; and one paraphrase-level reading sits inside a "verbatim" citation.

### Findings

- WARN: Uncited own-voice synthesis that also conflicts with the note's own quoted source, "What depends on what", first bullet: "The **biomarker link** (dietary cholesterol intake → serum LDL/total cholesterol) is comparatively less contested: the AHA advisory, the 2015 DGAC (via the AHA/ACC report it cites), and the meta-analyses Barnard cites all accept some intake→LDL effect at above-average intakes." No citation, no locator, no grounding-layer marker; "comparatively less contested" is the note's grading of the evidence; and the DGAC is quoted earlier in this very note as concluding "available evidence shows no appreciable relationship between consumption of dietary cholesterol and serum cholesterol" — so attributing acceptance of an intake→LDL effect to the DGAC is at best an inference the note does not show and does not label.
- WARN: Uncited proposition, section "A contested joint both sides surface": "Both papers flag these subgroup results as warranting caution given small sample sizes." No file link, prose locator, or grounding-layer marker — the only fully uncited substantive claim in the note. (The sibling diabetic-subgroup note quotes the Rong and Drouin-Chartier caution language verbatim; this sentence borrows the conclusion without the citation.)
- WARN: Own-voice comparative gloss in the same section: "both touching or crossing the null, weaker than Rong's". The relative-strength judgment is the note's, is not labelled as such, and is not made by either paper about the other.
- WARN: Paraphrase-level reading carried under a `verbatim` marker, section "The epidemiological contestation": the egg association "'were no longer significant after adjusting for dietary cholesterol consumption,' which the authors read as cholesterol being the operative pathway ([Zhong 2019](../sources/...), abstract, verbatim)". The quoted clause is verbatim; the authors' pathway *reading* is not in the quoted abstract text — the sibling note `zhong-vs-null-meta-analyses-epidemiological-dispute.md` correctly marks that same reading as paraphrase layer from Zhong's Results and Discussion. Marking it `verbatim` here silently upgrades a paraphrase.
- WARN: Own-voice evaluative glosses in synthesis, unlabelled: "the gap between the two documents is itself a contested point" (institutional section — no party is named as contesting it); "the final 2015-2020 policy split the difference (no number, retained caution)" and "The guideline positions rest on how those tiers are weighted. The 2015 DGAC leaned on the observational no-association evidence to drop the cap" ("What depends on what" — uncited causal accounts of why each body ruled as it did); and "this critique is not neutrally situated either" (funding section — the note's characterization, though the disclosures that follow are properly quoted).

### Suggested Revision

Give the "What depends on what" bullets the same evidential discipline as the position sections: either cite the passage in `../sources/` that each dependency claim rests on (with locator and grounding-layer marker), or label the bullet explicitly as this map's own structural observation. Fix the first bullet so it does not attribute an intake→LDL acceptance to the DGAC against the DGAC's quoted "no appreciable relationship" language. Add a three-part citation for the "Both papers flag these subgroup results as warranting caution" sentence, and re-mark Zhong's operative-pathway reading as paraphrase layer (Results/Discussion), matching the sibling note.

## Result: WARN
