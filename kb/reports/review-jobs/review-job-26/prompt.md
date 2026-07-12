Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-26/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/lhc/notes/wagner-sancho-lawsuit-objections-and-court-disposition.md :: kb/lhc/notes/COLLECTION.md (review job id: 26)

Pre-resolved markdown links by target note:

### kb/lhc/notes/wagner-sancho-lawsuit-objections-and-court-disposition.md

Resolved markdown links:
- [Sancho v. DOE dismissal order](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md) -> kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md
- [Cosmic Log, "Doomsday fears spark lawsuit"](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) -> kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md
- [Cosmic Log](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) -> kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md
- [dismissal order](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md) -> kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md
- [Ninth Circuit memorandum](../sources/sancho-v-doe-ninth-circuit-2010-memorandum.md) -> kb/lhc/sources/sancho-v-doe-ninth-circuit-2010-memorandum.md
- [Sancho v. DOE dismissal order (D. Haw. 2008)](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md) -> kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md
- [Sancho v. DOE Ninth Circuit memorandum (2010)](../sources/sancho-v-doe-ninth-circuit-2010-memorandum.md) -> kb/lhc/sources/sancho-v-doe-ninth-circuit-2010-memorandum.md
- [Cosmic Log, "Doomsday fears spark lawsuit" (2008)](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) -> kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md

Target note contents (authoritative for this job):
=== note: kb/lhc/notes/wagner-sancho-lawsuit-objections-and-court-disposition.md ===
---
description: Maps the 2008 Wagner/Sancho federal lawsuit — its three destruction theories, its cosmic-ray counterargument, the defendants' safety position, and the courts' purely jurisdictional disposition
type: kb/types/note.md
tags: [lhc-case, legal-challenge, position-map]
---

# The 2008 Wagner/Sancho lawsuit's objections and their disposition in court

This note maps the legal wing of the LHC black-hole controversy: what the plaintiffs in *Sancho v. U.S. Department of Energy* (D. Haw. 2008) asserted, what relief they sought, what the defending agencies asserted in response, and how the courts disposed of the case. A key structural fact of this sub-question: the courts resolved the case entirely on jurisdictional grounds and never ruled on the underlying physics — so the legal record closes the lawsuit without closing the safety debate. That is a fact of the record, not this note's assessment.

## The plaintiffs' destruction theories

Walter L. Wagner (a former nuclear safety officer who had earlier raised the same concerns about RHIC) and Luis Sancho filed the complaint on 2008-03-21 in the U.S. District Court for the District of Hawaii. The complaint's three theories, as recorded in the district court's restatement (the complaint itself is not captured; the court's BACKGROUND section, citing Compl. ¶ 13, is the citable record here):

> "(1) the creation of a runaway fusion reaction that would eventually convert all of Earth into a single, large 'strangelet'; (2) the creation of a 'micro black hole' into which the Earth would fall; and (3) the creation of a runaway reaction due to the formation of a 'magnetic monopole'"

([Sancho v. DOE dismissal order](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md), BACKGROUND section.) The same court restatement records that the plaintiffs themselves "do acknowledge, however, that various competing scientific theories exist regarding the outcome of the subatomic collisions" (Compl. ¶ 12 as cited there).

## The plaintiffs' answer to the cosmic-ray argument

Against the standard cosmic-ray safety argument (nature already performs higher-energy collisions without observed catastrophe), Wagner and Sancho posed a velocity/capture counterargument, as reported at filing time by Alan Boyle:

> "Perhaps cosmic-ray collisions really are creating tiny black holes or strangelets, but those little bits of doomsday zip by too fast to cause any trouble. In the LHC, they say, the bad stuff could hang around long enough to be captured by Earth's gravity and set off a catastrophe."

([Cosmic Log, "Doomsday fears spark lawsuit"](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md).) The same article records, in capture-time summary form only, the physicists' counter-counterargument (captured products should already have accumulated in neutron stars or gas clouds with visible effects, and none are seen) — the trimmed snapshot does not preserve that passage verbatim.

## What the suit sought

Per Boyle's filing-week report: a temporary restraining order putting the LHC on hold pending release and review of an updated CERN safety assessment, plus a full U.S. environmental review of the LHC project. Wagner, quoted directly: "We're going to need a minimum of four months to review whatever they're putting out." ([Cosmic Log](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md).) The district court's summary of the implicit legal theory: the federal defendants were obligated to satisfy the National Environmental Policy Act (NEPA) before LHC operation ([dismissal order](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md), opening paragraphs).

## The federal defendants' position

The U.S. agencies' position, as stated in the court record: "the LHC particle experiments have been thoroughly reviewed and are completely safe," resting on the declaration of Dr. Bruce Strauss (DOE Office of High Energy Physics), which attached the LSAG "Review of the Safety of LHC Collisions" and quoted its conclusion: "There is no basis for any concerns about the consequences of new particles or forms of matter that could possibly be produced by the LHC." ([dismissal order](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md), BACKGROUND section.) Fermilab spokeswoman Judy Jackson's sharper framing at filing time — that doomsday claimants had "cynically distorted" scientists' reluctance to declare anything absolutely impossible — survives only as a capture-time summary in the trimmed press snapshot ([Cosmic Log](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md)). CERN itself never appeared: it disputed service of process via a letter from the Swiss chargé d'affaires ([dismissal order](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md), PROCEDURAL HISTORY).

## The courts' disposition — jurisdictional at both levels

**District court (2008-09-26, Chief Judge Helen Gillmor):** dismissed for lack of subject-matter jurisdiction. The U.S. contribution ($531M, found to be under 10% of construction cost) and its non-voting observer status with "no role in financial, policy, or management decisions" meant no "major Federal action" under NEPA ([dismissal order](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md), ANALYSIS §§ A–C). The court explicitly located the safety debate outside its competence: "It is clear that Plaintiffs' action reflects disagreement among scientists about the possible ramifications of the operation of the Large Hadron Collider... The political process, and not NEPA, provides the appropriate forum in which to air policy disagreements." (ANALYSIS § IV, quoting *Metropolitan Edison*.)

**Ninth Circuit (2010-08-24, unpublished memorandum):** affirmed on standing rather than on the district court's NEPA ground. "Speculative fear of future harm does not constitute an injury in fact sufficient to confer standing." It added causality/redressability holdings: CERN "maintains total ownership, management, and operational control of the Collider," so a ruling against the U.S. agencies "would have no impact on CERN or Collider operations." ([Ninth Circuit memorandum](../sources/sancho-v-doe-ninth-circuit-2010-memorandum.md).) Provenance note: this snapshot was originally captured second-hand from NBC's verbatim quotation (the court's live PDF 404s), then upgraded to primary source — the memorandum's own PDF was recovered from a 2012 Wayback Machine archive of the ca9.uscourts.gov URL and independently corroborated against a CourtListener RECAP/PACER copy; the two are word-for-word identical and match the NBC text on every substantive sentence (see that snapshot's capture note for the verification chain).

Neither ruling evaluated any of the three destruction theories on the merits; physicist involvement in the case (an amicus brief by Sheldon Glashow, Frank Wilczek, and Richard Wilson, admitted 2008-09-26) is recorded in the docket but its content is not captured ([dismissal order](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md), PROCEDURAL HISTORY).

## Gaps in this map

- The complaint itself (Compl. ¶¶ 12–13 and the affidavits) is not captured; all complaint content here is second-hand through the court's restatement or press reporting.
- The Glashow/Wilczek/Wilson amicus brief is docket-recorded but not captured.
- Michio Kaku's per-scenario rebuttals and the physicists' counter-counterargument to the capture theory exist in the press snapshot only as capture-time summaries, so they are reported here without verbatim grounding.

---

Sources:

- [Sancho v. DOE dismissal order (D. Haw. 2008)](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md) — evidence: the court-authenticated record of the complaint's theories, the defendants' safety position, and the jurisdictional ruling
- [Sancho v. DOE Ninth Circuit memorandum (2010)](../sources/sancho-v-doe-ninth-circuit-2010-memorandum.md) — evidence: the standing-based affirmance; second-hand capture, see its capture note
- [Cosmic Log, "Doomsday fears spark lawsuit" (2008)](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) — evidence: filing-week statement of the scenarios, the capture counterargument, and Wagner's direct quotes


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
=== PAIR REVIEW START: kb/lhc/notes/wagner-sancho-lawsuit-objections-and-court-disposition.md :: kb/lhc/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/lhc/notes/wagner-sancho-lawsuit-objections-and-court-disposition.md :: kb/lhc/notes/COLLECTION.md ===
