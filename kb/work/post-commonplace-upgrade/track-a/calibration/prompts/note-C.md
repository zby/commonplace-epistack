Write a verdict for the requested (note, criterion) pair below.

This note is a candidate draft for the kb/lhc/notes/ casebook collection. Judge it as if it were being reviewed for entry into that collection.

Reading scope for this job:
- The note contents and the review criterion are included below. Do not read them from disk.
- Do not search the repository for this note, for other drafts of it, or for any surrounding context. Judge only the text below.

Output contract:
- Write exactly one markdown document to `kb/work/post-commonplace-upgrade/track-a/calibration/outputs/note-C-rep{REP}.md`.
- Give per-criterion findings against each bullet of the contract's `## Review` section, in order. For every finding, quote the exact offending text and give a locator (the section it appears in).
- For each of the five `## Review` bullets, state explicitly whether it is MET or UNMET.
- Include exactly one final result line: `## Result: PASS`, `## Result: WARN`, or `## Result: FAIL`. Make it the last non-empty line.
- Do not edit any file other than your output file.

Do not be lenient and do not manufacture findings. A note that meets the contract should PASS.

Requested pair:
- note-C.md :: kb/lhc/notes/COLLECTION.md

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


=== note: note-C.md ===
---
description: Position map for the strangelet branch of the LHC safety controversy — who asserts what about dangerous stable strangelets from LHC heavy-ion collisions, on what basis, and where the contestation attaches
type: kb/types/note.md
tags: [lhc-case, strangelet, position-map]
---

# Whether LHC heavy-ion collisions could produce dangerous strangelets

This is the strangelet sub-question of the LHC/black-hole-fears case. The case's root position-map note (mapping the black-hole branch) flags the strangelet, magnetic-monopole, and vacuum-bubble branches of the same controversy as unmapped; this note supplies the strangelet branch: could the LHC's heavy-ion collisions produce a stable strangelet capable of converting ordinary matter into strange matter? It maps the positions and their holders on that narrower question; it does not adjudicate which position is correct. (No in-collection link to the root note is given here because that note is presently held outside `kb/lhc/notes/` during a concurrent edit; link it in once both notes land in the collection.)

## The safety-review position

**LSAG (2008 CERN safety review):** the report's abstract states, verbatim, that "the good agreement of measurements of particle production at RHIC with simple thermodynamic models constrains severely the production of strangelets in heavy-ion collisions at the LHC, which also present no danger." ([LSAG report](kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md), abstract, verbatim.) This is structurally a different argument from the cosmic-ray-survival argument LSAG uses for black holes, vacuum bubbles, and magnetic monopoles: rather than arguing nature has already run the experiment, LSAG's strangelet section argues production itself is thermodynamically suppressed at LHC heavy-ion energies, based on how well RHIC's observed particle yields fit simple thermal/statistical models (snapshot §5 summary, paraphrase layer). The report's appendix extends this with (i) five numbered prior theoretical constraints on strangelet stability, (ii) a comparison of three candidate production mechanisms — thermal, coalescence, and distillation models — against RHIC data, and (iii) a summary of null results from direct experimental strangelet searches (STAR, NA52, SLIM) (snapshot Appendix summary, paraphrase layer). The appendix's qualitative closing restatement is quoted verbatim in the snapshot: strangelet formation from a hot heavy-ion "particle furnace" is disfavored "compared to the likelihood of producing an icecube in a furnace" (p.10, verbatim).

**U.S. Department of Energy (litigation posture, via the Strauss declaration):** in the Sancho v. DOE dismissal order, the court records that Dr. Bruce Strauss's declaration attaches the LSAG report and quotes its conclusion as: "There is no basis for any concerns about the consequences of new particles or forms of matter that could possibly be produced by the LHC." ([Sancho v. U.S. Dept. of Energy dismissal order](kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md), Background section, verbatim quotation of the Strauss declaration's characterization of the LSAG report.) This is a second-hand grounding layer: the court quoting a DOE declarant's characterization of LSAG's conclusion, phrased broadly enough ("new particles or forms of matter") to cover strangelets alongside the other hazard branches, but the court itself never engages the strangelet physics — its ruling was jurisdictional only (see below).

**Michio Kaku (rebuttal quoted in press coverage):** per Alan Boyle's Cosmic Log article, for each of the three doomsday scenarios the article "carries a rebuttal from physicist Michio Kaku," and for strangelets specifically, the article's own words are that Kaku called the scenario "a theory with 'no evidence.'" ([Cosmic Log, "Doomsday fears spark lawsuit"](kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md), bracketed capture-time summary block.) Grounding-layer caveat: this passage sits inside the snapshot's `[summary: ...]` bracket, which the snapshot's own capture note flags as "capture-time condensation, not article text" — so only the quoted words "no evidence" are attributable to the article (and, through it, to Kaku second-hand); the surrounding framing is the capturing agent's condensation of the article, one layer weaker than the snapshot's own-words paraphrase layer used elsewhere in this note.

## The objecting position

**Wagner and Sancho (the legal challenge):** the Sancho v. DOE complaint, as restated by the court, posited as its first of three destruction theories "the creation of a runaway fusion reaction that would eventually convert all of Earth into a single, large 'strangelet.'" ([Sancho v. U.S. Dept. of Energy dismissal order](kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md), Background section, ¶13 — court's verbatim restatement of Compl. ¶13, second-hand: the court's own paraphrase of the complaint, not the complaint itself.) The court also records that "Plaintiffs do acknowledge... that various competing scientific theories exist regarding the outcome of the subatomic collisions" (same paragraph, verbatim) — i.e., the plaintiffs' own filing conceded the point is scientifically contested rather than settled in their favor.

The contemporaneous press account gives a more specific mechanism and attributes it directly to Wagner and Sancho rather than to the court's restatement: "Smashing protons together at high enough energies could create new combinations of quarks... Sancho and Wagner worry that a nasty combination known as a stable, negatively charged strangelet could theoretically turn everything it touches into strangelets as well." ([Cosmic Log, "Doomsday fears spark lawsuit"](kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md), body text.) Grounding layer: second-hand — this is Alan Boyle's restatement of Wagner and Sancho's position, not a direct quotation from either plaintiff.

The same article records Wagner and Sancho's general counterargument to the cosmic-ray-survival reasoning, framed to cover both the black-hole and strangelet scenarios together: "Perhaps cosmic-ray collisions really are creating tiny black holes or strangelets, but those little bits of doomsday zip by too fast to cause any trouble. In the LHC, they say, the bad stuff could hang around long enough to be captured by Earth's gravity and set off a catastrophe." (Same source, body text, second-hand restatement of the plaintiffs' argument.) The article reports this met a "counter-counterargument" from unnamed physicists — that enough such particles should have been captured by neutron stars or gas clouds by now to leave visible effects, and none are seen (same source, bracketed capture-time summary — condensation layer, not article text verbatim).

## Adjacent methodological critique

**Ord, Hillerbrand & Sandberg** do not rebut the strangelet physics directly, but their §4.1, "True vacuum and strange matter formation," bears on the strangelet branch's use of cosmic-ray-survival reasoning generally: they relay "Tegmark & Bostrom's (2005) anthropic correction to that argument — that survivorship/observation-selection effects mean Earth's survival so far is weaker evidence for safety than it first appears, revising the RHIC accelerator risk estimate from <2×10⁻⁹/year to <10⁻¹²/year after correction." ([Ord, Hillerbrand & Sandberg (2008)](kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md), §4.1 summary, paraphrase layer — and second-hand as to the Tegmark & Bostrom argument itself, which is not independently captured.) Note this critique targets the cosmic-ray-survival style of argument specifically; LSAG's own strangelet conclusion (above) is grounded in RHIC production-rate thermodynamics rather than cosmic-ray survival, so the fit between this critique and LSAG's actual strangelet argument is not made explicit by either source (see Gaps).

The paper's general methodological claim — that a safety report's stated probability is really P(catastrophe | the report's own argument is sound), and that the probability the argument itself is flawed, P(¬A), can dominate the estimate — is developed generally in §2 and applied numerically to the black-hole argument in §4.3 (per the case-root note's summary and the source snapshot). The paper's own worked numeric example is black-hole-specific; these sources do not show Ord et al. running the same P(¬A) calculation against LSAG's strangelet argument specifically, so extending the critique to the strangelet branch is this note's own observation about scope, not a claim made in the source (see Gaps).

## What depends on what

- LSAG's strangelet-safety conclusion rests on the observed fit between RHIC particle-production data and simple thermal/coalescence/distillation models, plus null results from direct strangelet searches — a production-suppression argument, not the cosmic-ray-survival argument used for the black-hole, vacuum-bubble, and monopole branches.
- The DOE's litigation position rests on the same LSAG report, relayed through the Strauss declaration and quoted by the court.
- Wagner/Sancho's "runaway fusion into a single strangelet" theory and their "stable negatively charged strangelet" theory both attack LSAG's production-suppression premise directly, by positing that even suppressed production could yield one dangerous seed strangelet.
- Wagner/Sancho's capture counterargument (cosmic-ray strangelets escape too fast to matter; LHC-produced ones could be captured) attacks a survival-bound style of reasoning — but LSAG's actual strangelet argument as captured here does not visibly rely on a survival-bound (unlike its black-hole argument, which does use one); whether the plaintiffs' capture counterargument actually engages LSAG's production-suppression argument, or instead targets a different (perhaps earlier, uncaptured) form of the safety case, is not resolved by these sources.
- Ord et al.'s anthropic-correction critique attacks cosmic-ray-survival reasoning applied to "strange matter formation" generally, which may target an argument form closer to the 2003 baseline report or general public framing than to LSAG's captured production-suppression argument specifically.
- Kaku's "no evidence" rebuttal, as captured, gives no stated basis beyond the assertion itself.

## Gaps in this map

- No captured source records a physics rebuttal that directly engages Wagner/Sancho's specific "stable negative strangelet" mechanism the way Giddings & Mangano directly engage Plaga's black-hole scenario; the closest response captured is Kaku's brief press quote and LSAG's general production-suppression argument.
- Tegmark & Bostrom (2005), the source of the anthropic-correction critique Ord et al. relay, is not itself captured — this note's grounding of that argument is second-hand throughout.
- Whether LSAG's RHIC-thermodynamics argument for strangelets, or an earlier survival-bound-style argument, is what Wagner/Sancho's capture counterargument was actually responding to is unresolved in these sources.
- The 2003 LHC Safety Study Group report (CERN-2003-001), which the LSAG report explicitly updates and extends for strangelets, is not captured.
- No source in this set records a court or scientific body reaching the strangelet physics on the merits — the Sancho v. DOE dismissal was jurisdictional (NEPA "major Federal action" analysis) and never reached any of the plaintiffs' three theories.

---

Sources:

- [LSAG, Review of the Safety of LHC Collisions (2008)](kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md) — evidence: the commissioned safety review's RHIC-thermodynamics strangelet argument and appendix detail
- [Sancho v. U.S. Department of Energy, dismissal order (2008)](kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md) — evidence: the plaintiffs' "runaway fusion into a strangelet" theory as restated by the court, and DOE's litigation position via the Strauss declaration
- [Cosmic Log, "Doomsday fears spark lawsuit" (2008)](kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) — evidence: the plaintiffs' specific strangelet mechanism, their capture counterargument, and Kaku's press rebuttal
- [Ord, Hillerbrand & Sandberg (2008)](kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) — evidence: the anthropic-correction critique of cosmic-ray-survival reasoning as applied to strange-matter risk, and the general argument-reliability framework

