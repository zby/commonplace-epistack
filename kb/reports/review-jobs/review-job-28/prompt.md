Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-28/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/lhc/notes/whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md :: kb/lhc/notes/COLLECTION.md (review job id: 28)

Pre-resolved markdown links by target note:

### kb/lhc/notes/whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md

Resolved markdown links:
- [the black-hole branch](./whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md) -> kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md
- [LSAG report](../sources/lsag-2008-review-safety-lhc-collisions.md) -> kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md
- [Sancho v. DOE dismissal order](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md) -> kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md
- [Cosmic Log, "Doomsday fears spark lawsuit"](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) -> kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md
- [Cosmic Log](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) -> kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md
- [Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) -> kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md
- [the cosmic-ray-argument note](./lsag-cosmic-ray-argument-and-its-dependency-chain.md) -> kb/lhc/notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md
- [Whether the LHC could produce a dangerous stable micro black hole](./whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md) -> kb/lhc/notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md
- [The 2008 Wagner/Sancho lawsuit's objections and their disposition in court](./wagner-sancho-lawsuit-objections-and-court-disposition.md) -> kb/lhc/notes/wagner-sancho-lawsuit-objections-and-court-disposition.md
- [CERN LSAG's argument from cosmic-ray exposure and its dependency chain](./lsag-cosmic-ray-argument-and-its-dependency-chain.md) -> kb/lhc/notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md
- [LSAG, Review of the Safety of LHC Collisions (2008)](../sources/lsag-2008-review-safety-lhc-collisions.md) -> kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md
- [Sancho v. U.S. Department of Energy, dismissal order (2008)](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md) -> kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md
- [Cosmic Log, "Doomsday fears spark lawsuit" (2008)](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) -> kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md
- [Ord, Hillerbrand & Sandberg, Probing the Improbable (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) -> kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md

Target note contents (authoritative for this job):
=== note: kb/lhc/notes/whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md ===
---
description: Position map for the strangelet branch of the LHC safety controversy — who asserts what about dangerous strangelets from heavy-ion collisions, and where each contestation attaches
type: kb/types/note.md
tags: [lhc-case, position-map, strangelet-branch]
---

# Whether LHC heavy-ion collisions could produce dangerous strangelets

This is the strangelet sub-question of the LHC safety controversy, sibling to [the black-hole branch](./whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md): could LHC heavy-ion collisions produce a stable, negatively charged strangelet capable of converting ordinary matter it touches into more strangelets — a runaway "strange matter" catastrophe? This note maps the positions and their holders. No position here is asserted in this collection's own voice.

## The safety-review position

**LSAG (2008 safety review):** the report's abstract states the strangelet conclusion verbatim, alongside its black-hole and vacuum-bubble/monopole conclusions: "In the case of strangelets, the good agreement of measurements of particle production at RHIC with simple thermodynamic models constrains severely the production of strangelets in heavy-ion collisions at the LHC, which also present no danger." ([LSAG report](../sources/lsag-2008-review-safety-lhc-collisions.md), Abstract, verbatim.)

Unlike the black-hole, vacuum-bubble, and monopole arguments — which all rest on the cosmic-ray-survival comparison (nature has already run the experiment at higher energies without incident) — LSAG's strangelet argument is framed differently, resting instead on RHIC heavy-ion data agreeing with thermal/coalescence production models (snapshot §5 summary, paraphrase layer): "Uses RHIC particle-production data, well-fit by thermal/coalescence models, to argue strangelet formation (a hypothetical stable exotic nuclear state) is strongly suppressed at LHC heavy-ion energies, extending the 2003 report's conclusion." ([LSAG report](../sources/lsag-2008-review-safety-lhc-collisions.md), §5 "Strangelets" summary, paraphrase layer.)

The report's Appendix backs this with three further, distinct legs (snapshot Appendix summary, paraphrase layer): (a) five numbered prior theoretical constraints on strangelet stability; (b) an assessment of three candidate production mechanisms (thermal, coalescence, distillation) against RHIC data; and (c) a summary of direct experimental strangelet search null results (STAR, NA52, SLIM). It closes with a qualitative restatement, quoted verbatim in the snapshot: strangelet formation from a hot heavy-ion "particle furnace" is thermodynamically disfavored, "compared to the likelihood of producing an icecube in a furnace" ([LSAG report](../sources/lsag-2008-review-safety-lhc-collisions.md), Appendix, p.10, verbatim quoted fragment within the snapshot's paraphrase-layer summary).

## The objecting positions

**Wagner and Sancho (the legal challenge):** the complaint pleaded three destruction theories; the first, per the dismissal order's restatement of the complaint, was "the creation of a runaway fusion reaction that would eventually convert all of Earth into a single, large 'strangelet'" ([Sancho v. DOE dismissal order](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md), Background, quoting Compl. ¶13 — second-hand: the court's restatement of the pleaded complaint, not the complaint itself, which this KB has not captured directly).

A contemporaneous press account of the same plaintiffs' concern frames the mechanism somewhat differently: "Smashing protons together at high enough energies could create new combinations of quarks, the particles that protons are made of. Sancho and Wagner worry that a nasty combination known as a stable, negatively charged strangelet could theoretically turn everything it touches into strangelets as well." ([Cosmic Log, "Doomsday fears spark lawsuit"](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) — second-hand: Alan Boyle/NBC News's contemporaneous restatement of Wagner and Sancho's concern, preserved verbatim in the snapshot's captured article text.) These two second-hand renderings of the same plaintiffs' position — "runaway fusion reaction... single, large strangelet" (court, restating the complaint) versus "stable, negatively charged strangelet [that] could... turn everything it touches into strangelets" (Boyle, restating the plaintiffs directly) — differ in mechanism framing (fusion-driven planetary conversion vs. contact-conversion by a single seed particle). Neither source in this note's set captures the complaint's own text, so this note cannot resolve which framing is more faithful to what Wagner and Sancho actually argued; both attributions are recorded here rather than merged.

**Wagner and Sancho's cosmic-ray-timing counterargument:** the same press account records a counterargument the plaintiffs raised against the general cosmic-ray-survival rebuttal, applying explicitly to both black holes and strangelets: "Perhaps cosmic-ray collisions really are creating tiny black holes or strangelets, but those little bits of doomsday zip by too fast to cause any trouble. In the LHC, they say, the bad stuff could hang around long enough to be captured by Earth's gravity and set off a catastrophe." ([Cosmic Log](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) — second-hand: Boyle's restatement of Wagner and Sancho's argument, preserved verbatim in the snapshot's captured article text.)

**Michio Kaku (rebuttal, as reported):** the same article reports a rebuttal from physicist Michio Kaku specific to the strangelet scenario, captured only as a capture-time condensation of the underlying article: "the strangelet scenario is a theory with 'no evidence'" ([Cosmic Log](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md), bracketed capture-time summary — second-hand and paraphrase layer: per the snapshot's own capture note, bracketed `[summary: ...]` blocks are capture-time condensations by the capturing agent, not article text, though the quoted fragment "no evidence" is flagged within that condensation as likely drawn from Kaku's words in the original article).

**Physicists' counter-counterargument (as reported, unattributed to a named individual):** the same article reports a general physicist response to the cosmic-ray-timing counterargument, applicable to strangelets alongside black holes, as a capture-time condensation: enough captured particles should have been retained by neutron stars or gas clouds to leave visible effects, and none are observed ([Cosmic Log](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md), bracketed capture-time summary — second-hand and paraphrase layer, no individual physicist named).

## Ord, Hillerbrand & Sandberg's methodological critique (strangelet-specific angle)

Ord, Hillerbrand and Sandberg's paper groups strangelet risk with true-vacuum-decay risk in its applied section, addressing both via what they call "the cosmic ray argument" — natural high-energy collisions already occur without observed catastrophe (snapshot §4.1 summary, paraphrase layer). They note that Tegmark & Bostrom's (2005) anthropic correction to that argument — that survivorship/observation-selection effects mean Earth's continued existence is weaker evidence for safety than it first appears — revises a stated RHIC accelerator-risk estimate "from <2×10⁻⁹/year to <10⁻¹²/year after correction" ([Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md), §4.1 "True vacuum and strange matter formation" summary, paraphrase layer — second-hand as to Tegmark & Bostrom 2005, which this KB has not captured directly).

This note flags an attribution gap rather than resolving it: the snapshot's summary of §4.1 does not specify whether this cosmic-ray-argument critique is aimed at LSAG's 2008 strangelet argument specifically, or at an earlier strangelet-safety argument (e.g. from RHIC's own risk assessments) that LSAG's RHIC-thermodynamic-suppression argument is distinct from in form (see previous section — LSAG's own strangelet case rests on production-rate suppression, not directly on the cosmic-ray-survival comparison). Absent the paper's own text on this point, this note records Ord, Hillerbrand & Sandberg's critique as targeting "the cosmic ray argument" for strangelet risk in general, without asserting it lands on LSAG's specific argument.

Ord, Hillerbrand and Sandberg's broader methodological claim — that a safety report's stated probability is conditional on the report's own argument being sound, so the probability the argument itself is flawed can dominate the estimate — is general to the LHC risk literature and not strangelet-specific; their worked numerical example (snapshot §4.3 summary) is presented against "the LHC case" broadly rather than tied to the strangelet argument by name. Their overall conclusion, verbatim: "our analysis implies that the current safety report should not be the final word in the safety assessment of the LHC." ([Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md), quoted verbatim in the snapshot's "Notable inline claims" section.)

## What depends on what

- LSAG's strangelet conclusion rests on three distinct legs, per the snapshot: (a) RHIC particle-production data agreeing with thermal/coalescence production models, implying suppressed strangelet formation rates at LHC heavy-ion energies; (b) prior theoretical constraints on strangelet stability; and (c) null results from direct experimental strangelet searches (STAR, NA52, SLIM) — a different structure from the cosmic-ray-survival argument the same report uses for black holes, vacuum bubbles, and monopoles.
- Wagner and Sancho's objection attaches at two joints: a disagreement over the mechanism itself (contested even between two second-hand accounts of their own position — see above) and the cosmic-ray-timing counterargument, which attacks the same general cosmic-ray-comparison logic their black-hole objection also attacks (see [the cosmic-ray-argument note](./lsag-cosmic-ray-argument-and-its-dependency-chain.md) for the black-hole-branch parallel).
- Ord, Hillerbrand & Sandberg's anthropic-correction critique (via Tegmark & Bostrom) attaches specifically to "the cosmic ray argument" as a genre, which this note cannot confirm is the same argument LSAG uses for strangelets (LSAG's strangelet case is framed around RHIC thermodynamic data, not cosmic-ray survival) — flagged as an open joint rather than resolved.
- Ord, Hillerbrand & Sandberg's general P(¬A) framework (the probability a safety argument itself is flawed) applies in principle to LSAG's strangelet argument as it does to the black-hole argument, but their captured worked numerical example is not textually tied to the strangelet leg specifically.

## Gaps in this map

- The Wagner/Sancho complaint itself is not captured directly; both characterizations of the strangelet mechanism in this note are second-hand (the court's restatement and Boyle's press restatement), and they do not agree on the mechanism's framing.
- Tegmark & Bostrom (2005), the source of the anthropic/observation-selection correction Ord, Hillerbrand & Sandberg cite, is not captured in this collection.
- The earlier RHIC-era strangelet risk assessments (e.g. the Jaffe et al. line of work implied by Ord, Hillerbrand & Sandberg's RHIC accelerator-risk figures) are not captured, so this note cannot confirm whether Ord, Hillerbrand & Sandberg's "cosmic ray argument" critique bears on LSAG's 2008 LHC-specific strangelet argument or only on that earlier RHIC literature.
- LSAG's Appendix (the five theoretical stability constraints, the thermal/coalescence/distillation production-mechanism assessment, and the STAR/NA52/SLIM experimental search summary) is captured here only via the snapshot's paraphrase-layer summary; the sibling PDF's Appendix has not been read for verbatim detail.
- Michio Kaku's rebuttal and the unattributed "physicists' counter-counterargument" are both captured only as bracketed capture-time condensations of the Cosmic Log article, not as verbatim article text — see that snapshot's capture note.
- This note maps only the strangelet branch; per the case root note, the vacuum-bubble and magnetic-monopole branches of the same controversy remain unmapped.

---

Relevant Notes:

- [Whether the LHC could produce a dangerous stable micro black hole](./whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md) — the case root; this note supplies its formerly unmapped strangelet branch
- [The 2008 Wagner/Sancho lawsuit's objections and their disposition in court](./wagner-sancho-lawsuit-objections-and-court-disposition.md) — the legal vehicle for the strangelet theory mapped here; dismissed jurisdictionally
- [CERN LSAG's argument from cosmic-ray exposure and its dependency chain](./lsag-cosmic-ray-argument-and-its-dependency-chain.md) — the survival-style argument the capture counterargument targets, distinct from LSAG's strangelet argument

Sources:

- [LSAG, Review of the Safety of LHC Collisions (2008)](../sources/lsag-2008-review-safety-lhc-collisions.md) — evidence: the commissioned safety review's strangelet-specific abstract conclusion, §5 summary, and Appendix backing legs
- [Sancho v. U.S. Department of Energy, dismissal order (2008)](../sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md) — evidence: the court's restatement of the pleaded strangelet destruction theory
- [Cosmic Log, "Doomsday fears spark lawsuit" (2008)](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) — evidence: a contemporaneous press restatement of the plaintiffs' strangelet concern, their cosmic-ray-timing counterargument, and reported rebuttals
- [Ord, Hillerbrand & Sandberg, Probing the Improbable (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) — evidence: the methodological critique's strangelet-specific application (§4.1) and its general argument-reliability framework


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
=== PAIR REVIEW START: kb/lhc/notes/whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md :: kb/lhc/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/lhc/notes/whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md :: kb/lhc/notes/COLLECTION.md ===
