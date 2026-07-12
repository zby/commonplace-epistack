---
review_job_id: 22
review_pair_id: 22
note_path: kb/eggs/notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md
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

This is the strongest of the eggs casebook notes against the collection contract: topical title naming both sides rather than a verdict; every position quoted from its own abstract with file link, prose locator and grounding-layer marker; the Zhong "operative pathway" reading explicitly demoted to paraphrase layer rather than smuggled into the verbatim quote; the Drouin-Chartier rebuttal marked as "Drouin-Chartier's own attributed characterization of Zhong, not this note's assessment, and not an independently verified finding"; and the final "What depends on what" bullet self-labelled as "a structural observation about the shape of the evidence, not a claim about which side's estimate is closer to the truth". Two things fall short of the `## Review` test: an unattributed, uncited independence claim about the three sources' cohort sets — the exact "overlapping cohorts ... to independent evidence" failure the last bullet of the test names, and one the note's own Gaps section undercuts — plus a few analytical connectives in the note's voice that are not labelled as such.

### Findings

- WARN: Uncited own-voice independence claim, section "Where the dispute turns" → "Sample and follow-up differences": "None of the three sources' primary cohort sets overlaps with either of the other two's." No citation, locator, or grounding-layer marker; no source is quoted as asserting non-overlap. It is also in tension with the note's own Gaps bullet — "Whether Drouin-Chartier's own updated meta-analysis (33 risk estimates) includes or excludes the Zhong 2019 estimate itself is not established from this snapshot's capture" — and with Rong's pooling of five unnamed US cohorts, whose identity the note does not establish. Asserting evidential independence across the three papers is precisely what the contract's provenance bullet forbids doing silently.
- WARN: Unlabelled own-voice analytical connective, same section ("Confounding control"): "which is the descriptive basis for suspecting they could distort an unadjusted or under-adjusted estimate". The correlation figures are verbatim from Drouin-Chartier's abstract; the inferential bridge ("descriptive basis for suspecting") is the note's own reasoning and is not marked as such.
- WARN: Unlabelled own-voice methodological assertion, "Shared observational design": "None of the sources in this dispute can, by design, rule out residual confounding as an explanation for either the positive or the null result". Zhong's own limitation is properly paraphrase-marked in the next clause, but the generalization across all three papers is the note's, stated without attribution or a note's-own label.
- INFO: Incomplete citation form in the framing paragraph: "Rong's own Design field states 'Dose-response meta-analysis of prospective cohort studies' (verbatim); Drouin-Chartier's own Design field states ... (verbatim)" carries a locator and a marker but no file-level link to the snapshot at the point of use (the links appear later and in the footer). The three-part convention asks for the link at the citation.

### Suggested Revision

Replace the non-overlap sentence with what the capture actually supports — Zhong's six named cohorts and Drouin-Chartier's three named cohorts are disjoint sets, while Rong's five US cohorts and Drouin-Chartier's 33 pooled risk estimates are not identified in this capture — and move the independence question into Gaps alongside the existing "includes or excludes the Zhong estimate" bullet. Label the two analytical bridges ("descriptive basis for suspecting", "None of the sources ... can, by design, rule out residual confounding") as this map's own observations, in the manner the note already uses for its final dependency bullet. Add the file links to the Design-field citations in the framing paragraph.

## Result: WARN
