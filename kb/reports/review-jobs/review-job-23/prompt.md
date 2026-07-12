Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-23/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/lhc/notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md :: kb/lhc/notes/COLLECTION.md (review job id: 23)

Pre-resolved markdown links by target note:

### kb/lhc/notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md

Resolved markdown links:
- [LSAG report](../sources/lsag-2008-review-safety-lhc-collisions.md) -> kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md
- [CERN LHC overview page](../sources/cern-lhc-overview.md) -> kb/lhc/sources/cern-lhc-overview.md
- [Giddings & Mangano 2008](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md) -> kb/lhc/sources/giddings-mangano-2008-astrophysical-implications-black-holes.md
- [Cosmic Log 2008](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) -> kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md
- [the lawsuit note](./wagner-sancho-lawsuit-objections-and-court-disposition.md) -> kb/lhc/notes/wagner-sancho-lawsuit-objections-and-court-disposition.md
- [Plaga 2008/2009](../sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md) -> kb/lhc/sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md
- [the dispute note](./plaga-giddings-mangano-metastable-black-hole-dispute.md) -> kb/lhc/notes/plaga-giddings-mangano-metastable-black-hole-dispute.md
- [Ord et al. 2008](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) -> kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md
- [the argument-reliability note](./ord-hillerbrand-sandberg-argument-reliability-critique.md) -> kb/lhc/notes/ord-hillerbrand-sandberg-argument-reliability-critique.md
- [LSAG, Review of the Safety of LHC Collisions (2008)](../sources/lsag-2008-review-safety-lhc-collisions.md) -> kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md
- [Giddings & Mangano, Astrophysical Implications (2008)](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md) -> kb/lhc/sources/giddings-mangano-2008-astrophysical-implications-black-holes.md
- [Cosmic Log, "Doomsday fears spark lawsuit" (2008)](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) -> kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md
- [Plaga (2008/2009)](../sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md) -> kb/lhc/sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md
- [Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) -> kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md
- [Whether the LHC could produce a dangerous stable micro black hole](./whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md) -> kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md

Target note contents (authoritative for this job):
=== note: kb/lhc/notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md ===
---
description: Maps the safety review's cosmic-ray argument — its methodology, the velocity/capture limitation both sides flag, the white-dwarf/neutron-star repair, and where each objection attaches
type: kb/types/note.md
tags: [lhc-case, argument-structure]
---

# CERN LSAG's argument from cosmic-ray exposure and its dependency chain

The cosmic-ray argument is the load-bearing structure of the LHC safety case: nature already performs collisions at and above LHC energies, and the survival of the bombarded bodies bounds the risk. This note maps that argument's structure — including the limitation acknowledged on both sides of the controversy and the repair built for it — and where each objection attaches. Whether the argument succeeds is not adjudicated here.

## The argument as its proponents state it

**The methodology (LSAG):** reason from what nature has already tested, rather than from unconstrained theory alone (LSAG snapshot §1, paraphrase layer). The quantitative core, verbatim: "Nature has already conducted the equivalent of about a hundred thousand LHC experimental programmes on Earth already – and the planet still exists." ([LSAG report](../sources/lsag-2008-review-safety-lhc-collisions.md), §2.) The report's abstract extends the sample beyond Earth: "We recall the rates for the collisions of cosmic rays with the Earth, Sun, neutron stars, white dwarfs and other astronomical bodies at energies higher than the LHC. The stability of astronomical bodies indicates that such collisions cannot be dangerous." (Verbatim.)

**CERN's public compression of the same argument:** "The Universe as a whole produces more than 10 million million LHC-like experiments per second. If such phenomena were dangerous or destructive, it would contradict what we see: stars, galaxies and the Earth still exist." ([CERN LHC overview page](../sources/cern-lhc-overview.md), safety FAQ, verbatim.)

## The acknowledged limitation — flagged by both sides

The naive Earth-survival version of the argument has a kinematic gap: cosmic-ray-produced objects are fast-moving relative to Earth, while collider-produced ones can be created nearly at rest and thus gravitationally trapped.

- **Giddings & Mangano (proponents) flag it themselves:** their introduction motivates the whole paper by noting that the cosmic-ray argument "does not automatically transfer" to LHC-produced, low-velocity black holes (G&M snapshot §1, paraphrase layer — [Giddings & Mangano 2008](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md)).
- **Wagner & Sancho (objectors) raise the same gap:** "those little bits of doomsday zip by too fast to cause any trouble. In the LHC, they say, the bad stuff could hang around long enough to be captured by Earth's gravity" ([Cosmic Log 2008](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md), verbatim).

The two parties agree on the gap and diverge on what follows from it: Giddings & Mangano derive a repair; the plaintiffs asked a court to halt operations pending review (see [the lawsuit note](./wagner-sancho-lawsuit-objections-and-court-disposition.md)).

## The repair: dense-body bounds

Giddings & Mangano's repair replaces Earth-survival with the survival of bodies dense enough to stop even fast cosmic-ray-produced black holes: white dwarfs and neutron stars. If stable black holes with dangerous accretion rates could be produced, cosmic rays striking those bodies "would then catalyze their decay on timescales incompatible with their known lifetimes" (abstract, verbatim). Their §9 conclusion works this through per extra-dimension count D, finding the potentially dangerous parameter ranges excluded by observed billion-year-old white dwarfs and neutron stars (G&M snapshot §9 summary, paraphrase layer, with the chain-of-hypotheticals passage quoted verbatim there). LSAG's report then cites and summarizes this result rather than re-deriving it (LSAG snapshot §4, paraphrase layer).

## Where the objections attach

- **Plaga attacks the repair's sensitivity:** his scenario-3 black holes would radiate at levels "too small to be astrophysically detectable (~10⁻⁷ of solar luminosity, undetectable against white-dwarf cooling)" — so dense-body survival would not exclude them (Plaga snapshot §3.3, paraphrase layer — [Plaga 2008/2009](../sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md)). He separately claims G&M's own mass-threshold constraint (M_min > 3 M₅) leaves sub-threshold black holes outside their exclusion (Plaga snapshot §4, paraphrase layer). Giddings & Mangano's rebuttal and the exchange's non-convergent end are mapped in [the dispute note](./plaga-giddings-mangano-metastable-black-hole-dispute.md).
- **Ord, Hillerbrand & Sandberg attack the argument's error budget, not its joints:** they note (reporting Tegmark & Bostrom's 2005 anthropic correction) that Earth's survival is weaker evidence than it appears once observation-selection effects are counted — survivors are the only ones who get to run the argument (Ord et al. snapshot §4.1, paraphrase layer — [Ord et al. 2008](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md)); and their central claim is that any such argument's headline probability must be discounted by the probability the argument itself is flawed (see [the argument-reliability note](./ord-hillerbrand-sandberg-argument-reliability-critique.md)).

## The dependency chain, compactly

LHC-is-safe conclusion (LSAG/CERN) ← Hawking decay of any produced black holes; and, independently of Hawking decay ← charged-black-hole stopping + neutral-black-hole dense-body bounds (Giddings & Mangano) ← observed longevity of white dwarfs / neutron stars + accretion/stopping derivations (G&M §§3–8, uncaptured in detail) ← the hypothetical chain G&M themselves name (TeV-scale gravity correct, Hawking radiation fails, suppression spares charge-neutralization). Plaga contests the dense-body-bounds link; Wagner/Sancho contested the naive Earth-survival link (which the proponents had already conceded and rerouted around); Ord et al. discount the chain as a whole.

## Gaps in this map

- The quantitative middle of Giddings & Mangano (§§3–8: stopping, accretion, production-rate derivations) is unread even in the captured PDF — every dependency above that passes through those sections rests on the snapshot's paraphrase of §§1 and 9.
- The Tegmark & Bostrom (2005) anthropic-correction paper is not captured; it enters only via Ord et al.'s report of it.
- LSAG's Fig. 1 (the cosmic-ray flux data grounding the "hundred thousand programmes" figure) is viewed but not reproduced in the snapshot; the underlying flux measurements are uncaptured.

---

Sources:

- [LSAG, Review of the Safety of LHC Collisions (2008)](../sources/lsag-2008-review-safety-lhc-collisions.md) — evidence: the cosmic-ray argument's canonical statement and quantitative core
- [CERN LHC overview page](../sources/cern-lhc-overview.md) — evidence: the institutional compression of the argument
- [Giddings & Mangano, Astrophysical Implications (2008)](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md) — evidence: the self-flagged limitation and the dense-body repair
- [Cosmic Log, "Doomsday fears spark lawsuit" (2008)](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) — evidence: the objectors' statement of the same limitation
- [Plaga (2008/2009)](../sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md) — evidence: the sensitivity and threshold objections to the repair
- [Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) — evidence: the anthropic and argument-reliability discounts

Relevant Notes:

- [Whether the LHC could produce a dangerous stable micro black hole](./whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md) — the case root this argument map hangs under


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
=== PAIR REVIEW START: kb/lhc/notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md :: kb/lhc/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/lhc/notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md :: kb/lhc/notes/COLLECTION.md ===
