Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-27/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md :: kb/lhc/notes/COLLECTION.md (review job id: 27)

Pre-resolved markdown links by target note:

### kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md

Resolved markdown links:
- [CERN LHC overview page](../sources/cern-lhc-overview.md) -> kb/lhc/sources/cern-lhc-overview.md
- [LSAG report](../sources/lsag-2008-review-safety-lhc-collisions.md) -> kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md
- [Giddings & Mangano 2008](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md) -> kb/lhc/sources/giddings-mangano-2008-astrophysical-implications-black-holes.md
- [the lawsuit note](./wagner-sancho-lawsuit-objections-and-court-disposition.md) -> kb/lhc/notes/wagner-sancho-lawsuit-objections-and-court-disposition.md
- [Plaga 2008/2009](../sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md) -> kb/lhc/sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md
- [G&M reply](../sources/giddings-mangano-2008-comments-metastable-black-holes.md) -> kb/lhc/sources/giddings-mangano-2008-comments-metastable-black-holes.md
- [the dispute note](./plaga-giddings-mangano-metastable-black-hole-dispute.md) -> kb/lhc/notes/plaga-giddings-mangano-metastable-black-hole-dispute.md
- [Ord et al. 2008](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) -> kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md
- [the argument-reliability note](./ord-hillerbrand-sandberg-argument-reliability-critique.md) -> kb/lhc/notes/ord-hillerbrand-sandberg-argument-reliability-critique.md
- [the strangelet note](./whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md) -> kb/lhc/notes/whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md
- [LSAG, Review of the Safety of LHC Collisions (2008)](../sources/lsag-2008-review-safety-lhc-collisions.md) -> kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md
- [Giddings & Mangano, Astrophysical Implications (2008)](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md) -> kb/lhc/sources/giddings-mangano-2008-astrophysical-implications-black-holes.md
- [Plaga (2008/2009)](../sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md) -> kb/lhc/sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md
- [Giddings & Mangano, Comments (2008)](../sources/giddings-mangano-2008-comments-metastable-black-holes.md) -> kb/lhc/sources/giddings-mangano-2008-comments-metastable-black-holes.md
- [Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) -> kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md

Target note contents (authoritative for this job):
=== note: kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md ===
---
description: Root position map for the black-hole branch of the LHC safety controversy — who asserts what about dangerous stable micro black holes, on what basis, and where each contestation attaches
type: kb/types/note.md
tags: [lhc-case, position-map, case-root]
---

# Whether the LHC could produce a dangerous stable micro black hole

This is the root sub-question of the LHC/black-hole-fears case: could LHC collisions produce a micro black hole that persists and grows dangerously? This note maps the positions and their holders; the argument-level detail lives in the linked companion notes. No position here is asserted in this collection's own voice.

## The safety-review position and its layers

**CERN (institutional voice, current public FAQ):** "According to Einstein's theory of relativity, it is impossible for LHC to produce black holes. However, some speculative theories predict the production of microscopic black holes. All these theories predict that these particles would disintegrate immediately." ([CERN LHC overview page](../sources/cern-lhc-overview.md), safety FAQ.) The same page asserts that the expert risk assessment "was independently reviewed and endorsed by three other societies of physicists – the American Physical Society, the UK Institute of Physics, and the German Physical Society" — an endorsement chain this KB has not captured directly (see gaps).

**LSAG — the commissioned 2008 safety review (Ellis, Giudice, Mangano, Tkachev, Wiedemann):** headline conclusion, verbatim: "there is no basis for any conceivable threat from the LHC. Indeed, theoretical and experimental developments since 2003 have reinforced this conclusion." ([LSAG report](../sources/lsag-2008-review-safety-lhc-collisions.md), Conclusions.) For micro black holes specifically the report's argument is two-pronged (per the snapshot's summary of its §4, paraphrase layer): (a) any LHC-producible black holes are expected to Hawking-decay near-instantly; (b) even granting stability, charged ones would stop in ordinary matter and neutral ones are bounded by the survival of denser astronomical bodies exposed to cosmic rays.

**Giddings & Mangano — the technical backbone:** their 97-page paper derives the astrophysical bounds LSAG cites rather than re-derives. Their abstract, verbatim: "conservative arguments based on detailed calculations and the best-available scientific knowledge, including solid astronomical data, conclude, from multiple perspectives, that there is no risk of any significance whatsoever from such black holes." ([Giddings & Mangano 2008](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md).) Notably, the authors themselves frame their bounds as contingent on a chain of hypotheticals — TeV-scale gravity being correct ("a somewhat unlikely possibility"), Hawking radiation failing ("an exceedingly improbable, if not impossible, scenario"), and a mechanism suppressing Hawking decay while leaving charge-neutralization intact ("very difficult to conceive") — quoted verbatim in the snapshot from the paper's §9.

## The objecting positions

**Wagner and Sancho (the legal challenge):** among their three destruction theories was "the creation of a 'micro black hole' into which the Earth would fall" (court-recorded complaint restatement), backed by a velocity/capture counterargument to the cosmic-ray comparison. Mapped in [the lawsuit note](./wagner-sancho-lawsuit-objections-and-court-disposition.md); the courts disposed of the case jurisdictionally without reaching the physics.

**Rainer Plaga (dissenting physicist):** asserts a third, microcanonical treatment of micro black holes under which they become quasistable, accrete at the Eddington limit, and radiate dangerously while remaining "undetectable in existing astrophysical observations and thus evad[ing] a recent exclusion of risks from subnuclear black holes by Giddings & Mangano" ([Plaga 2008/2009](../sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md), abstract, verbatim). Giddings & Mangano rebut with a recomputation finding a factor-10²³ error and conclude their original results "remain robust" ([G&M reply](../sources/giddings-mangano-2008-comments-metastable-black-holes.md), verbatim). The exchange, including Plaga's reply maintaining his position, is mapped in [the dispute note](./plaga-giddings-mangano-metastable-black-hole-dispute.md).

**Ord, Hillerbrand & Sandberg (methodological critique):** target not the physics but the reliability of the safety argument itself — a report's low probability estimate is conditional on its own argument being sound, and the probability of argument failure can dominate the estimate. Their conclusion, verbatim: "our analysis implies that the current safety report should not be the final word in the safety assessment of the LHC." ([Ord et al. 2008](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md).) Mapped in [the argument-reliability note](./ord-hillerbrand-sandberg-argument-reliability-critique.md). The same paper characterizes Giddings & Mangano's multi-leg structure approvingly as "a good example of how risks can be more effectively bounded through multiple sub-arguments" (snapshot §4.2, paraphrase layer) — the critique and the safety case are not simply opposed.

## What depends on what

The safety-review position is a dependency chain, with each contestation attaching at a specific joint:

- CERN's public FAQ rests on the expert review (it links the LSAG report as its authority).
- LSAG's black-hole conclusion rests on Hawking decay, and — for the stable-black-hole hypothetical — on Giddings & Mangano's stopping/accretion bounds (LSAG snapshot §4 summary: LSAG "cites and summarizes rather than re-derives").
- Giddings & Mangano's bounds rest on well-tested physics plus astronomical observations (billion-year-old white dwarfs and neutron stars), and — by the authors' own account — matter only if the chain of hypotheticals above holds.
- Wagner/Sancho's capture counterargument attacks the naive cosmic-ray comparison — a limitation Giddings & Mangano's introduction also flags (collider products are slow, cosmic-ray products fast; snapshot §1, paraphrase layer) and claims to repair via the dense-body bounds.
- Plaga attacks the repaired joint: he claims a parameter region where the dense-body bounds lose sensitivity.
- Ord et al. attack no single joint but the chain's overall error probability.

## Gaps in this map

- The 2003 LHC Safety Study Group report (CERN-2003-001), the baseline LSAG updates, is not captured.
- The APS / Institute of Physics / German Physical Society endorsements asserted by CERN's FAQ are not captured.
- Koch, Bleicher & Stöcker's independent exclusion paper and Casadio, Fabi & Harms's opposite-conclusion paper (both named in Plaga's paper) are not captured.
- Otto Rössler's publicly prominent objections (a separate dissent line from Plaga's) are entirely absent from this casebook so far.
- Giddings & Mangano's quantitative middle sections (§§3–8, the actual accretion derivations) are unread even in the captured PDF — see that snapshot's capture note.
- This note maps only the black-hole branch. The strangelet branch is now mapped in [the strangelet note](./whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md); the magnetic-monopole and vacuum-bubble branches remain unmapped.

---

Sources:

- [CERN LHC overview page](../sources/cern-lhc-overview.md) — evidence: CERN's current institutional safety position and claimed endorsement chain
- [LSAG, Review of the Safety of LHC Collisions (2008)](../sources/lsag-2008-review-safety-lhc-collisions.md) — evidence: the commissioned safety review's conclusion and two-pronged black-hole argument
- [Giddings & Mangano, Astrophysical Implications (2008)](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md) — evidence: the technical bounds and the authors' own chain-of-hypotheticals framing
- [Plaga (2008/2009)](../sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md) — evidence: the dissenting scenario-3 claim
- [Giddings & Mangano, Comments (2008)](../sources/giddings-mangano-2008-comments-metastable-black-holes.md) — evidence: the rebuttal to Plaga
- [Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) — evidence: the argument-reliability critique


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
=== PAIR REVIEW START: kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md :: kb/lhc/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md :: kb/lhc/notes/COLLECTION.md ===
