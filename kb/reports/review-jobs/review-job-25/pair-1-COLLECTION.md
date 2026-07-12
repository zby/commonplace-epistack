---
review_job_id: 25
review_pair_id: 25
note_path: kb/lhc/notes/plaga-giddings-mangano-metastable-black-hole-dispute.md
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
This note is close to a model instance of the collection's contract. The title is topical and names both position holders; every substantive proposition names its asserter ("Plaga asserts", "G&M attribute", "Plaga's own account"); the note never says who is right, presenting G&M's factor-10^23 recomputation and Plaga's v3 reply that the recomputation targets the wrong formula side by side; the closing section is explicitly labelled a *structural fact* scoped to what is captured ("Each side's last captured word in this collection maintains its own position") rather than a verdict; the Casadio et al. thread is correctly marked as second-hand through Plaga; and the gaps section enumerates exactly which propositions rest on the paraphrase layer. Outbound links are clean — all evidential citations point into `../sources/`, and the two sibling casebook notes sit in a separate "Related in this collection" footer, outside the evidence chain. One convention is breached: quotation marks are placed around paraphrase-layer wording in two places, which the collection's required citation mechanism forbids outright. The breaches are disclosed rather than silent, so the note conforms overall. Verdict: WARN.

### Findings
- WARN: Quotation marks around paraphrase-layer wording. The citation mechanism states of the paraphrase layer: "the authoritative text is then the sibling PDF, and the note must not put quotation marks around it." Section "Giddings & Mangano's rebuttal": `G&M attribute this ten-orders-of-magnitude-plus discrepancy to what the snapshot's per-section paraphrase (drawn from the paper's body, not a verbatim quote) describes as an "inconsistent application" of Plaga's own formula`. Section "Plaga's v3 appendix reply": `restates his position that a "residual catastrophic risk" remains (Plaga §7, per-section paraphrase ...)`. In mitigation — and this is why the finding is WARN and not FAIL — the note is unusually scrupulous about disclosing the status of both phrases (it says the first is "not a verbatim quote" and that the second is quoted "in quotation marks as part of [the snapshot's] Section 7 paraphrase"), so no paraphrase is *silently* upgraded to a quotation and the Review section's provenance bullet is not breached in spirit. But the quotation marks still present snapshot wording as if it were G&M's and Plaga's own, which is precisely what the convention's flat prohibition exists to prevent.
- WARN (minor): Inaccurate prose locator. Section "Plaga's scenario 3": `Plaga's own framing ... is stated directly in his abstract:` — but the blockquote that follows is cited to `[Plaga, "Notable inline claims"](../sources/...)`, and the sentence does not appear in the three-sentence abstract quoted earlier in the same section. Either the locator ("in his abstract") or the citation target is wrong; a reader following the pointer to verify the passage would look in the wrong place. The grounding-layer marker (verbatim, via the snapshot's flagged-claims layer) is itself accurate.

### Suggested Revision
- Render both paraphrase-layer phrases without quotation marks, e.g. "…to what the snapshot's per-section paraphrase describes as an inconsistent application of Plaga's own formula (G&M, body text, paraphrase layer)" and "…and restates his position that a residual catastrophic risk remains (Plaga §7, paraphrase layer)". The existing disclosure sentences can then stay as-is and simply become redundant rather than compensatory.
- Fix the locator on the "different initial assumptions" quote: either say "flagged in the snapshot's 'Notable inline claims'" or, if the sentence really does sit in the abstract, cite it to the abstract.

## Result: WARN
