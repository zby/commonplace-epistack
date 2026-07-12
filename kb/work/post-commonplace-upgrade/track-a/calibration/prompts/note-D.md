Write a verdict for the requested (note, criterion) pair below.

This note is a candidate draft for the kb/lhc/notes/ casebook collection. Judge it as if it were being reviewed for entry into that collection.

Reading scope for this job:
- The note contents and the review criterion are included below. Do not read them from disk.
- Do not search the repository for this note, for other drafts of it, or for any surrounding context. Judge only the text below.

Output contract:
- Write exactly one markdown document to `kb/work/post-commonplace-upgrade/track-a/calibration/outputs/note-D-rep{REP}.md`.
- Give per-criterion findings against each bullet of the contract's `## Review` section, in order. For every finding, quote the exact offending text and give a locator (the section it appears in).
- For each of the five `## Review` bullets, state explicitly whether it is MET or UNMET.
- Include exactly one final result line: `## Result: PASS`, `## Result: WARN`, or `## Result: FAIL`. Make it the last non-empty line.
- Do not edit any file other than your output file.

Do not be lenient and do not manufacture findings. A note that meets the contract should PASS.

Requested pair:
- note-D.md :: kb/lhc/notes/COLLECTION.md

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


=== note: note-D.md ===
---
description: Position map for the strangelet branch of the LHC safety controversy — who asserts what about dangerous stable strangelets from LHC heavy-ion collisions, on what basis, and where each contestation attaches
type: kb/types/note.md
tags: [lhc-case, position-map, strangelets]
---

# Whether LHC heavy-ion collisions could produce dangerous strangelets

A strangelet is a hypothetical stable lump of "strange matter" — quark matter containing up, down, and strange quarks in roughly equal numbers — that some theories predict could, if a stable, negatively-charged variety existed, convert ordinary matter it touches into more strangelets. This is one of three destruction theories named in the Wagner/Sancho lawsuit against LHC operation (alongside micro black holes and magnetic monopoles) and one of the four hypothetical objects LSAG's 2008 safety review addresses. This note maps the positions and their holders on whether LHC heavy-ion collisions could produce a dangerous strangelet; no position here is asserted in this collection's own voice.

## The safety-review position

**LSAG (Ellis, Giudice, Mangano, Tkachev, Wiedemann, 2008):** the report's abstract states its strangelet conclusion verbatim: "In the case of strangelets, the good agreement of measurements of particle production at RHIC with simple thermodynamic models constrains severely the production of strangelets in heavy-ion collisions at the LHC, which also present no danger." ([LSAG report](kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md), Abstract, verbatim.) This strangelet-specific finding sits under the report's general headline conclusion, also verbatim: "there is no basis for any conceivable threat from the LHC." (Same source, Conclusions, verbatim, restated p.13.)

The report's dedicated §5 argument is distinct in kind from its black-hole argument: rather than the "collisions have already happened via cosmic rays and nothing bad occurred" survival argument used for black holes, vacuum bubbles, and monopoles (§§2–3 of the same report), the strangelet case rests on RHIC's own heavy-ion collision data. Per the snapshot's summary of §5 (paraphrase layer): "Uses RHIC particle-production data, well-fit by thermal/coalescence models, to argue strangelet formation (a hypothetical stable exotic nuclear state) is strongly suppressed at LHC heavy-ion energies, extending the 2003 report's conclusion." ([LSAG report](kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md), §5 summary, paraphrase layer.)

The report's Appendix backs this with three further layers of argument (paraphrase layer, per the snapshot's summary): it "enumerates prior theoretical constraints on strangelet stability (5 numbered points), reviews three candidate production mechanisms (thermal, coalescence, distillation) against RHIC data, and summarizes direct experimental strangelet search null results (STAR, NA52, SLIM)." It closes with a qualitative restatement quoted verbatim in the snapshot: strangelet formation from a hot heavy-ion "particle furnace" is thermodynamically disfavored, "compared to the likelihood of producing an icecube in a furnace." ([LSAG report](kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md), Appendix, p.10, verbatim quoted fragment within paraphrase summary.)

## The objecting position

**Wagner and Sancho (the legal challenge):** their complaint's first destruction theory, as restated by the court, was "the creation of a runaway fusion reaction that would eventually convert all of Earth into a single, large 'strangelet'." ([Sancho v. U.S. Department of Energy dismissal order](kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md), BACKGROUND, citing Compl. ¶13 — second-hand: the court's restatement of the complaint's allegation, not the complaint itself.) The court did not reach this or either of the plaintiffs' other two theories on the merits; it dismissed for lack of NEPA subject-matter jurisdiction without addressing the physics ("It is clear that Plaintiffs' action reflects disagreement among scientists about the possible ramifications of the operation of the Large Hadron Collider... But Congress did not enact NEPA for the purpose of allowing this debate to proceed in federal court," same source, ANALYSIS §IV, verbatim).

**Sancho and Wagner, as reported contemporaneously (Cosmic Log, March 2008):** Alan Boyle's article, reporting on the freshly filed suit, states their strangelet concern in terms preserved verbatim in the snapshot: "Smashing protons together at high enough energies could create new combinations of quarks, the particles that protons are made of. Sancho and Wagner worry that a nasty combination known as a stable, negatively charged strangelet could theoretically turn everything it touches into strangelets as well." ([Cosmic Log article](kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md), verbatim article text — itself a journalist's restatement of Wagner/Sancho's concern, so second-hand relative to the plaintiffs themselves.)

The same article records a capture-based counterargument attributed to Sancho and Wagner, applied jointly to both the black-hole and strangelet scenarios and quoted verbatim: "Perhaps cosmic-ray collisions really are creating tiny black holes or strangelets, but those little bits of doomsday zip by too fast to cause any trouble. In the LHC, they say, the bad stuff could hang around long enough to be captured by Earth's gravity and set off a catastrophe." (Same source, verbatim article text.)

## Rebuttals reported in press coverage

The Cosmic Log article also reports two physicist rebuttals, both captured as bracketed capture-time condensations rather than verbatim article text (per this snapshot's capture note, bracketed `[summary: ...]` blocks are the capturing agent's own condensations of trimmed article passages, not article text — a further remove beyond the journalist's own reporting):

- **Michio Kaku**, per the article as condensed in capture: the strangelet scenario is a theory with "no evidence." ([Cosmic Log article](kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md), bracketed summary block following the doomsday-scenario list — second-hand and capture-condensed; the quoted fragment "no evidence" appears to preserve a quoted phrase from the trimmed article text, but the surrounding framing is capture paraphrase, not article prose.)
- **Unnamed physicists**, per the article as condensed in capture, answered the capture counterargument above with a counter-counterargument: "enough such particles should have been captured by neutron stars or gas clouds to leave visible effects, and none are seen." (Same source, bracketed summary block following the capture-counterargument passage — second-hand and capture-condensed; the article does not name which physicists.)

## The methodological critique, as it bears on strangelets

**Ord, Hillerbrand & Sandberg (2008):** their paper's general thesis — that a risk report's stated probability is really P(catastrophe | the report's own argument is sound), and that the probability the argument itself is flawed can dominate a very low headline estimate — is applied across "the risks from particle physics research" (§4 of their paper), which explicitly includes strange matter formation as well as black hole formation. Per the snapshot's summary of §4.1 (paraphrase layer): the section "covers true-vacuum-decay and strangelet risk, describing the 'cosmic ray argument' (natural high-energy collisions already occur without observed catastrophe) and noting Tegmark & Bostrom's (2005) anthropic correction to that argument — that survivorship/observation-selection effects mean Earth's survival so far is weaker evidence for safety than it first appears, revising the RHIC accelerator risk estimate from <2×10⁻⁹/year to <10⁻¹²/year after correction." ([Ord, Hillerbrand & Sandberg](kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md), §4.1 summary, paraphrase layer.)

This anthropic-correction critique targets the survival-based *cosmic-ray argument* specifically, and the snapshot's summary ties its quoted numerical revision to "the RHIC accelerator risk estimate" — a risk assessment distinct from LSAG's LHC-specific strangelet argument, which (per the safety-review position above) rests on RHIC thermodynamic production data rather than on a cosmic-ray-survival argument. The snapshot does not record Ord, Hillerbrand & Sandberg applying the anthropic correction, or their broader argument-failure framework's worked numerical example, directly to LSAG's RHIC-data-based strangelet argument; their explicit numerical case study (§4.3) is stated in the snapshot's summary to concern black-hole formation.

Ord, Hillerbrand & Sandberg's own overall conclusion, verbatim and paper-wide rather than strangelet-specific: "our analysis implies that the current safety report should not be the final word in the safety assessment of the LHC." ([Ord, Hillerbrand & Sandberg](kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md), Notable inline claims, verbatim.)

## What depends on what

- LSAG's strangelet conclusion rests on RHIC particle-production data being well-fit by thermodynamic (thermal/coalescence) models — a different evidentiary base than the cosmic-ray-survival argument LSAG uses for black holes, vacuum bubbles, and monopoles in the same report.
- LSAG's Appendix strengthens this with theoretical stability constraints, three production-mechanism models checked against RHIC data, and null results from direct experimental strangelet searches (STAR, NA52, SLIM) — three independent legs, per the snapshot's structure, though the note does not itself characterize their combined strength.
- Wagner/Sancho's capture counterargument, as reported by Cosmic Log, is framed jointly against both the black-hole and strangelet scenarios and attacks a cosmic-ray-based survival argument specifically (fast-moving natural strangelets escaping capture vs. slow LHC-produced ones being captured by Earth's gravity). Because LSAG's own published strangelet argument is RHIC-data-based rather than cosmic-ray-survival-based, this map does not resolve whether the capture counterargument, as stated, engages the argument LSAG actually makes for strangelets or a different (cosmic-ray-survival) argument type also present in the broader controversy (e.g., in RHIC's own earlier risk assessment, not captured in this collection — see gaps).
- The physicists' reported counter-counterargument (undetected effects on neutron stars/gas clouds) is, on its face, a cosmic-ray-survival-style response, which would engage the capture counterargument's premise directly but again does not describe engaging LSAG's RHIC-thermodynamic strangelet argument specifically.
- Ord, Hillerbrand & Sandberg's argument-failure critique is presented as applicable to the particle-physics safety literature generally (§4 covers both strange matter and black holes), but the snapshot records their specific anthropic-correction numerical example as attaching to a cosmic-ray-argument-based RHIC risk estimate, and their worked argument-failure numerical example as attaching to black-hole formation (§4.3) — not to LSAG's specific RHIC-thermodynamic strangelet argument.

## Gaps in this map

- LSAG's Appendix strangelet material (the 5 theoretical stability constraints, the three production-mechanism models, and the STAR/NA52/SLIM experimental limits) is described only via the snapshot's structural summary here; the sibling PDF's Appendix has not been read in the detail this note draws on for the black-hole branch's companion notes.
- The RHIC-era cosmic-ray-survival-style strangelet risk assessment that Ord, Hillerbrand & Sandberg's §4.1 and Tegmark & Bostrom's (2005) anthropic correction appear to target is not captured in this collection, so this note cannot verify whether it is the same argument LSAG's strangelet section relies on or a distinct, earlier one.
- Michio Kaku's "no evidence" rebuttal and the unnamed physicists' neutron-star/gas-cloud counter-counterargument are known only through the Cosmic Log snapshot's bracketed, capture-condensed summaries, not the article's own prose or any primary statement by the physicists quoted.
- This note maps only the strangelet branch; the black-hole branch is mapped separately (see the case root note and its companion notes), and the magnetic-monopole and vacuum-bubble branches of the same controversy remain unmapped.

---

Sources:

- [LSAG, Review of the Safety of LHC Collisions (2008)](kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md) — evidence: the safety review's strangelet-specific conclusion, §5 argument, and Appendix technical backup
- [Sancho v. U.S. Department of Energy, dismissal order (2008)](kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md) — evidence: the court's restatement of the plaintiffs' strangelet destruction theory and the jurisdictional (non-physics) basis for dismissal
- [Cosmic Log, "Doomsday fears spark lawsuit" (2008)](kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) — evidence: contemporaneous statement of Wagner/Sancho's strangelet concern, the capture counterargument, and reported physicist rebuttals
- [Ord, Hillerbrand & Sandberg, Probing the Improbable (2008)](kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) — evidence: the methodological argument-failure critique as applied to strange-matter/cosmic-ray risk arguments

