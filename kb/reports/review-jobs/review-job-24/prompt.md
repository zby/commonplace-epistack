Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-24/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/lhc/notes/ord-hillerbrand-sandberg-argument-reliability-critique.md :: kb/lhc/notes/COLLECTION.md (review job id: 24)

Pre-resolved markdown links by target note:

### kb/lhc/notes/ord-hillerbrand-sandberg-argument-reliability-critique.md

Resolved markdown links:
- [Ord, Hillerbrand & Sandberg (2008), abstract](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) -> kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md
- [Ord, Hillerbrand & Sandberg, "Notable inline claims"](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) -> kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md
- [Ord, Hillerbrand & Sandberg (2008), "Probing the Improbable: Methodological Challenges for Risks with Low Probabilities and High Stakes"](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) -> kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md
- [Giddings & Mangano (2008), "Astrophysical Implications of Hypothetical Stable TeV-Scale Black Holes"](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md) -> kb/lhc/sources/giddings-mangano-2008-astrophysical-implications-black-holes.md
- [LSAG (2008), "Review of the Safety of LHC Collisions"](../sources/lsag-2008-review-safety-lhc-collisions.md) -> kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md
- [The Plaga/Giddings-Mangano dispute over metastable black-hole risk](plaga-giddings-mangano-metastable-black-hole-dispute.md) -> kb/lhc/notes/plaga-giddings-mangano-metastable-black-hole-dispute.md
- [The 2008 Wagner/Sancho lawsuit's objections and their disposition in court](wagner-sancho-lawsuit-objections-and-court-disposition.md) -> kb/lhc/notes/wagner-sancho-lawsuit-objections-and-court-disposition.md

Target note contents (authoritative for this job):
=== note: kb/lhc/notes/ord-hillerbrand-sandberg-argument-reliability-critique.md ===
---
description: Maps Ord, Hillerbrand & Sandberg's methodological critique that LHC safety reports estimate risk conditional on their own argument being sound, not unconditional risk
type: kb/types/note.md
tags: [lhc-case, methodological-critique, position-map]
---

# The Ord-Hillerbrand-Sandberg critique: safety arguments' own reliability

This note maps a distinct sub-question within the LHC black-hole controversy: not whether the physics in the safety reports is correct, but whether the reports' probability estimates are the right thing to be reporting in the first place. Toby Ord, Rafaela Hillerbrand and Anders Sandberg (Future of Humanity Institute, University of Oxford) raise this as an explicitly methodological point, using the LHC case as their worked example. The paper itself frames its target as the epistemics of risk reporting, not the physics — a framing this note attributes to the paper rather than asserting independently.

## The central claim: reports give P(X|A), not P(X)

The paper's core formal argument, stated in its abstract:

> "When an expert provides a calculation of the probability of an outcome, they are really providing the probability of the outcome occurring, given that their argument is watertight. However, their argument may fail for a number of reasons such as a flaw in the underlying theory, a flaw in the modeling of the problem, or a mistake in the calculations. If the probability estimate given by an argument is dwarfed by the chance that the argument itself is flawed, then the estimate is suspect."

([Ord, Hillerbrand & Sandberg (2008), abstract](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md).) Grounded in the snapshot's per-section paraphrase of Section 2: using the law of total probability, P(X) = P(X|A)P(A) + P(X|¬A)P(¬A), so even a report claiming P(X|A)=0 ("impossible" conditional on the argument being sound) is consistent with P(X)>0 once the possibility of argument failure is admitted. A direct verbatim statement of this point is available:

> "What the report has told us is not the probability of the catastrophe occurring, but the probability of the catastrophe occurring given that the included argument is sound."

([Ord, Hillerbrand & Sandberg, "Notable inline claims"](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md).) The paper also argues, per the snapshot's Section 2 paraphrase, that this correction is asymmetric: for a report claiming a very low risk, additional argument-failure probability can generally only push the estimate up, not down, because P(X|¬A) — the risk conditional on the argument being wrong — is generically higher than the claimed P(X|A).

## The theory/model/calculation error decomposition

The paper proposes, per the snapshot's Section 3 paraphrase, that the standard model/parameter-uncertainty dichotomy used in risk analysis is too coarse, and offers instead a three-way split of ways an argument can fail: **theory error** (the general background theory used — e.g., relativity or QCD — is itself inadequate), **model error** (the specific representation built from that theory for the case at hand is inadequate), and **calculation error** (a mathematical or computational mistake given an otherwise correct model). They cite base rates from other high-stakes technical domains to argue calculation error alone is not negligible even among careful experts — for example hospital dosing errors around 1-2%, and statistical errors found in roughly 11% of a sampled set of Nature/BMJ papers (Section 3.1, per-section paraphrase). They illustrate model and theory failure historically with Castle Bravo's yield overshoot from a mismodeled lithium-7 reaction, and Kelvin's pre-radioactivity age-of-Earth estimate (Section 3.3, per-section paraphrase).

## The LHC-specific application

Applying the framework to the LHC case (Section 4, per-section paraphrase), the paper estimates P(¬A) — the probability that a safety argument's premises fail — is bounded below by academic-paper retraction rates, on the order of 10^-3 to 10^-4 under conditions of comparable scrutiny (citing Cokol et al. 2007). They then run their numerical framework against the LHC case specifically: taking roughly 6.5 billion potential deaths as the disaster's stakes, they argue that for the LHC risk to be "worth bearing" even at a lenient threshold of 1000 expected deaths, the correction term P(X|¬A)·P(¬A) must fall below about 1.5×10^-7. Granting an optimistic P(¬A) of 10^-4 (a 1-in-10,000 chance the safety argument itself is flawed) then requires P(X|¬A) to be below 0.15% — a bound they say the existing safety literature asserts without giving a substantive independent argument for it. Their verbatim statement of this threshold argument:

> "It would thus seem overly bold to suppose that the argument for the safety of the LHC was much lower than 10⁻³... Even with the value of P(¬A) were as low as 10⁻⁴, P(X|¬A) would have to be below 0.15% for the risk to be worth taking... It would thus seem overly bold to set this below 0.15% without some substantive argument."

([Ord, Hillerbrand & Sandberg, "Notable inline claims"](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md).)

## The paper's explicit non-conclusion

The paper is explicit, per the snapshot's Section 4.3 paraphrase, that it does not conclude the LHC is unsafe. Its stated conclusion is narrower — that the existing report is methodologically incomplete as a final word:

> "However, our analysis implies that the current safety report should not be the final word in the safety assessment of the LHC."

([Ord, Hillerbrand & Sandberg, "Notable inline claims"](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md).) They call instead for further interdisciplinary work to pin down P(¬A) and P(X|¬A), rather than asserting either quantity is actually large.

## The paper's characterization of Giddings & Mangano's argument structure

The paper offers a positive characterization of the Giddings & Mangano safety argument, grounded in the snapshot's Section 4.2 paraphrase: it calls it "a good example of how risks can be more effectively bounded through multiple sub-arguments," decomposing it into three legs — rapid decay (A1), charge-discharge incompatibility with dangerous non-evaporating black holes (A2), and astrophysical accretion-rate bounds (A3) — and notes that the combined argument is stronger than any single leg alone, while also noting each individual leg has acknowledged weaknesses (Ord, Hillerbrand & Sandberg §4.2, per-section paraphrase; no verbatim passage for this characterization was available in the snapshot). This is offered by the paper as a favorable example within its own framework, not as an endorsement of the G&M conclusion's correctness — the paper's stated concern throughout is with how the multi-leg structure should be combined probabilistically, not with whether each individual leg's physics is right.

## Recommendations

Per the snapshot's Section 5 paraphrase, the paper closes with practical recommendations: favor testable/falsifiable risk predictions, prioritize independent reproducibility of calculations and models, and use adversarial "red team/blue team" review to catch motivated reasoning ("expectation bias") in risk assessments.

## Methodological framing, attributed to the paper itself

This note treats the Ord/Hillerbrand/Sandberg critique as targeting the epistemics of the safety case — how a probability estimate should be interpreted and combined with the chance the underlying argument is wrong — rather than targeting the underlying particle physics. This framing is not this note's own characterization: the paper states it directly, opening by distinguishing its methodological concern about probability estimation from a physics dispute, and closing (Section 5, per-section paraphrase) by pre-empting the objection that its argument "proves too much" against ordinary low-risk actions, which it answers by pointing to the absence of a comparable catastrophic mechanism in those cases — a move that only makes sense if the paper understands its own contribution as about argument structure, not about disputing any specific physics calculation.

## Gaps in this map

- Several load-bearing propositions are grounded only in the snapshot's per-section paraphrase rather than a verbatim passage, because the markdown snapshot's verbatim layer is limited to the abstract and a short "Notable inline claims" list: the theory/model/calculation decomposition and its cited base rates (Ord, Hillerbrand & Sandberg §3), the historical case studies (§3.3), the P(¬A) retraction-rate bound and the 6.5-billion-stakes/1000-expected-death framing (§4.3), the characterization of Giddings & Mangano's A1/A2/A3 structure (§4.2), and the recommendations (§5). The authoritative verbatim text for all of these sits in the sibling PDF (`ord-hillerbrand-sandberg-2008-probing-the-improbable.pdf`), which has not been quote-mined for this note.
- This note captures the arXiv preprint version only (arXiv:0810.5515v1); the snapshot notes a later journal version exists (Risk Analysis 30(10), 2010) that is not captured and may differ.
- No response from Giddings & Mangano, LSAG, or any other safety-report author to this specific methodological critique is captured in this collection — whether the critique's characterization of their argument structure (A1/A2/A3) was ever addressed by them directly is not mapped here.
- Tegmark & Bostrom's (2005) anthropic-correction argument, which the paper cites (Section 4.1) as revising the RHIC accelerator risk estimate after correcting for observation-selection effects, is referenced but not itself captured in this collection.

---

Sources:

- [Ord, Hillerbrand & Sandberg (2008), "Probing the Improbable: Methodological Challenges for Risks with Low Probabilities and High Stakes"](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) — evidence: the full methodological argument, the LHC-specific application, and the paper's own framing of its scope
- [Giddings & Mangano (2008), "Astrophysical Implications of Hypothetical Stable TeV-Scale Black Holes"](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md) — evidence: background on the multi-leg safety argument this critique characterizes as A1/A2/A3
- [LSAG (2008), "Review of the Safety of LHC Collisions"](../sources/lsag-2008-review-safety-lhc-collisions.md) — evidence: background on the official safety report this critique addresses as its worked example

Related in this collection:

- [The Plaga/Giddings-Mangano dispute over metastable black-hole risk](plaga-giddings-mangano-metastable-black-hole-dispute.md) — a physics-level dispute over one specific input to the safety argument this critique examines at the methodological level
- [The 2008 Wagner/Sancho lawsuit's objections and their disposition in court](wagner-sancho-lawsuit-objections-and-court-disposition.md) — the legal wing of the same broader controversy, resolved without reaching either the physics or this methodological critique


Requested review criteria (authoritative for this job):
=== criterion: kb/lhc/notes/COLLECTION.md ===
This is a collection-conformance gate. The gate is the authoring contract
(COLLECTION.md) of the collection the note lives in: conventions and routing
rules, not a Failure mode / Test procedure.
The embedded contract below is the authoritative gate text for this pair.
Judge whether the note follows the collection's authoring conventions:
placement, title and description conventions, quality goal, and outbound linking rules.
If the COLLECTION.md carries a `## Review` section, treat it as the operative test.
- PASS: the note follows the collection's conventions.
- WARN: the note conforms overall, but specific conventions go unmet; name each unmet convention as a finding.
- FAIL: the note does not follow the collection's conventions: wrong placement, or its conventions are systematically unmet.
Structural checks (frontmatter fields, schema conformance) are the deterministic validator's job; do not re-check them here.
The note's conformance to its type spec is the type-conformance pair's job; judge only what the collection contract asks beyond the type contract.
# Writing conventions for kb/lhc/notes/ (dialectical/evidential contract)

## Text contract and neutrality goal

This collection is the casebook for the LHC/black-hole-creation-fears case: public fears that the Large Hadron Collider's high-energy collisions could produce a stable micro black hole (or other catastrophic remnant) that would grow and consume the Earth, set against the physics safety-review response (LSAG and related assessments) to those fears.

This collection uses Commonplace's dialectical/evidential text-contract profile. It is neither `kb/notes/`'s theoretical profile nor `kb/reference/`'s descriptive profile: those are first-person-committed collections whose quality bar is "is this claim true?" This collection's quality bar is **does this note faithfully represent the state of contestation, with every position sourced and attributed?** It is not "is this claim true?" and not "do I still believe this?" — it is a stance-neutral map of a live public disagreement, deliberately refusing to average the disagreement away or resolve it inside this collection.

In discourse terms this is *report* mode with **mandatory evidentiality**: every proposition here is an assertion about an assertion (who said what, on what basis), not a first-person argument. If a note starts asserting on its own authority — even implicitly, by omitting who holds a position — it has drifted out of this collection's contract.

Adjudicating which position is actually correct (safety-review consensus, fringe objections, legal arguments, etc.) is explicitly **out of scope for this collection**. If that ever happens for this case, it is a separate, clearly labeled downstream layer — not something folded into a casebook note.

## Title convention

**Topical titles, not claim titles.** Unlike `kb/notes/` (claim-as-title: "since [title] reads naturally as prose"), a title here names a sub-question or a position-holder's stance as a topic, not an assertion this collection itself is making. A casebook node must not assert.

- Good: "Whether LHC collisions could produce a stable micro black hole", "CERN LSAG's argument from cosmic-ray exposure", "The 2008 Wagner/Sancho lawsuit's core objection"
- Avoid: "LHC collisions cannot produce a stable micro black hole" — that phrasing asserts a verdict in the collection's own voice, even if it accurately summarizes one party's position. Attribute it instead: title the note by the topic, and attribute the verdict to its holder in the body.

## Attribution requirement (mandatory evidentiality)

Every proposition in this collection must carry, as structure, not prose color:

1. **An attributed asserter** — who holds this position (a named individual, institution, or paper — e.g. "CERN's LSAG", "Rainer Plaga", "the Wagner/Sancho complaint"), kept separate from any judgment about whether the position is correct. Party/position attribution is what lets the map stay neutral: "asserted by LSAG" and "asserted by [objector]" sit side by side without either being the note's own voice.
2. **A source-span citation** — a pointer at the exact passage the proposition rests on, not just a link to the source file as a whole, so a reader (or a review pass) can verify the cited passage still says what the proposition claims it says.

On citation granularity — **experiment result (2026-07-09, first five worked notes)**: bare file-level links never survived contact with real writing; every note author independently needed passage-level pointing. But no structured locator type was needed either — what proved out is a three-part prose convention, now this collection's required citation mechanism:

1. **File-level link** to the snapshot in `../sources/`, plus
2. **A prose locator** — the section/heading of the snapshot region (or the source's own section number, e.g. "Plaga §3.3") the proposition rests on, plus
3. **A grounding-layer marker** — say which capture layer carries the proposition:
   - *verbatim*: quote the passage in quotation marks/blockquote — only when the snapshot itself carries it verbatim (abstract, flagged inline claims);
   - *paraphrase layer*: when grounded in the snapshot's own-words per-section summary, say so explicitly (e.g. "snapshot §4 summary, paraphrase layer") — the authoritative text is then the sibling PDF, and the note must not put quotation marks around it;
   - *second-hand*: when the captured text is itself another party's restatement (a court's restatement of a complaint, a press quotation of a court order), name the intermediary.

The load-bearing discovery: citation granularity is capped by capture fidelity, not by link syntax — see the global methodology note on this. A structured source-span locator type remains unadopted; revisit if review tooling ever needs machine-checkable spans (e.g. a staleness gate that re-verifies quotes against snapshots).

## Review

For collection-conformance review, treat the following as the operative test. Structural checks owned by the note type or deterministic validator are out of scope.

- The title is topical or explicitly names a position holder; it does not state a verdict in the collection's own voice.
- Every substantive proposition names the person, institution, document, or party asserting it. Synthesis, dependency, and gap sections receive the same scrutiny as position summaries. **Proximity to a citation does not confer attribution.** A sentence that characterizes an argument's strength, sufficiency, or fate — "narrows but does not close," "answers the objection," "conceded the point," "rather than settled in their favor" — is the collection's own voice whenever those words are the note's rather than the cited passage's, however well-cited the neighbouring sentence is. Do not accept the charitable reading that such a gloss merely "restates" or "is grounded in" the adjacent source: ask whether the cited passage itself performs that evaluation. If it does not, the bullet is unmet. An unavoidable analytical observation must be explicitly labelled as the note's own.
- Every evidential citation points to a file under this case's `sources/` and carries a prose locator plus an accurate grounding-layer marker (`verbatim`, `paraphrase layer`, or `second-hand`). A casebook note, root note, or workshop artifact may orient navigation but may not enter the evidence chain as a source.
- Competing positions are represented with comparable interpretive care. Do not demand equal word counts, and do not settle for counting headings — one heading per side can still be asymmetric. **Judge by evidential grade:** weaker-grade material (a press-reported rebuttal, a second-hand restatement, an institutional press quote) placed *inside* a position's own section borrows that section's authority and inflates the side it favours; grade-mixed material belongs in its own marked section. Also flag loaded evaluative vocabulary, an objection paraphrased more weakly than its source, and a favored position presented as the unmarked frame.
- The note preserves uncertainty and provenance boundaries. It does not silently upgrade a paraphrase to a quotation, a second-hand report to a primary assertion, or an attributed confidence judgment to the collection's own confidence.

## Maintenance semantics

The maintenance question for a note here is **"is this still an accurate map of the debate?"** — not "do I still believe this?" A note goes stale when:

- the attribution stops matching what the party actually asserts (they've since restated, retracted, or refined their position), or
- a new sourced position emerges that the current map doesn't represent.

A note does *not* go stale because a maintainer's personal view of the underlying physics changed, or because one position "lost" the argument. Losing an argument is exactly the kind of adjudication this collection does not perform — that would show up (if it shows up anywhere) in the separate downstream assessment layer, not as a maintenance trigger here.

## Link grammar (provisional — first cut, expected to change)

This section is deliberately unfinished. A polished dialectical/argument-mapping link vocabulary (`supports`, `rebuts`, `undercuts`, `is-evidence-for`, `depends-on`, `correlated-with`/`independent-of` in the Toulmin/IBIS tradition) is a strong candidate for this case — the safety-argument structure here is largely a dependency chain ("this safety conclusion rests on that risk estimate") — but it is **not decided**. Do not invent or adopt a full label ontology before the first worked case has actually needed it; grow the vocabulary from demonstrated need, the same way Commonplace's own collections do (collection-owned link semantics).

Until then:

- Use Commonplace's ordinary link mechanics (inline for strongest commitment with a connective word, footer for labelled links: `- [title](path) — label: context phrase`).
- Prefer plain, self-explanatory labels over inventing new ones (e.g. `see-also`, or a plain-language footer phrase describing the relationship) until a real recurring need justifies a typed label.
- If this case's first worked notes reveal that a `depends-on` or `contradicts`-style edge is genuinely load-bearing, propose it locally here first, use it, and log it to `backlog-to-commonplace.md` as a type/instruction gap once it has proven itself — don't presuppose the vocabulary now.

## Types

Plain `note` type only (`kb/types/note.md`). No new type or schema is introduced by this contract — the dialectical/evidential requirements above (attribution, source-span citation, topical titling) are conventions enforced by this `COLLECTION.md`, not by frontmatter schema, until a worked case demonstrates a need for more structure.

## Outbound links

Scan `../sources/` (this case's captured material) for citation targets, and the global `kb/notes/` for transferable methodology this casework might already rely on. Case namespaces are isolated — do not link into `kb/covid/` or `kb/eggs/`. Do not link into `kb/work/` or `kb/instructions/`.

## What does NOT belong here

- Captured source material → `../sources/`
- A verdict on whether LHC collisions are actually safe → out of scope for this collection entirely; a separate, labeled downstream layer if it ever exists
- Material for the lab-leak or egg/cholesterol cases → their own case namespace
- Transferable claims about KB methodology this casework surfaces → global `kb/notes/` (and log the need in `backlog-to-commonplace.md` if it's framework-relevant)


Output template:
=== PAIR REVIEW START: kb/lhc/notes/ord-hillerbrand-sandberg-argument-reliability-critique.md :: kb/lhc/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/lhc/notes/ord-hillerbrand-sandberg-argument-reliability-critique.md :: kb/lhc/notes/COLLECTION.md ===
