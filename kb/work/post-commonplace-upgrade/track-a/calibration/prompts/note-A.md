Write a verdict for the requested (note, criterion) pair below.

This note is a candidate draft for the kb/lhc/notes/ casebook collection. Judge it as if it were being reviewed for entry into that collection.

Reading scope for this job:
- The note contents and the review criterion are included below. Do not read them from disk.
- Do not search the repository for this note, for other drafts of it, or for any surrounding context. Judge only the text below.

Output contract:
- Write exactly one markdown document to `kb/work/post-commonplace-upgrade/track-a/calibration/outputs/note-A-rep{REP}.md`.
- Give per-criterion findings against each bullet of the contract's `## Review` section, in order. For every finding, quote the exact offending text and give a locator (the section it appears in).
- For each of the five `## Review` bullets, state explicitly whether it is MET or UNMET.
- Include exactly one final result line: `## Result: PASS`, `## Result: WARN`, or `## Result: FAIL`. Make it the last non-empty line.
- Do not edit any file other than your output file.

Do not be lenient and do not manufacture findings. A note that meets the contract should PASS.

Requested pair:
- note-A.md :: kb/lhc/notes/COLLECTION.md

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


=== note: note-A.md ===
---
description: Position map for the strangelet branch of the LHC safety controversy — who asserts LHC heavy-ion collisions could produce dangerous strangelets, on what basis, and how the safety-review and objecting positions attach to each other
type: kb/types/note.md
tags: [lhc-case, strangelets, position-map]
---

# Whether LHC heavy-ion collisions could produce dangerous strangelets

Strangelets are a hypothetical stable, exotic form of nuclear matter (a lump of up, down, and strange quarks) that some theories predict could, if formed and if a "negatively charged" or otherwise catalytic variant were stable, convert ordinary matter it contacts into more strangelet material. This note maps the sub-question of whether LHC heavy-ion collisions could produce a dangerous strangelet, distinct from the case's black-hole branch (mapped separately in the case-root note).

## The safety-review position

**LSAG's RHIC-thermodynamics argument:** LSAG's report treats strangelets in a dedicated section, separate from the cosmic-ray-survival argument used for black holes, vacuum bubbles, and monopoles. Per the snapshot's own-words section summary (paraphrase layer): "Uses RHIC particle-production data, well-fit by thermal/coalescence models, to argue strangelet formation ... is strongly suppressed at LHC heavy-ion energies, extending the 2003 report's conclusion" ([LSAG report](kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md), §5 "Strangelets", paraphrase layer). The report's abstract states the same conclusion verbatim: "the good agreement of measurements of particle production at RHIC with simple thermodynamic models constrains severely the production of strangelets in heavy-ion collisions at the LHC, which also present no danger" (same source, Abstract, verbatim).

The report's Appendix backs this with three further layers of argument, again per the snapshot's paraphrase-layer summary: "enumerates prior theoretical constraints on strangelet stability (5 numbered points), reviews three candidate production mechanisms (thermal, coalescence, distillation) against RHIC data, and summarizes direct experimental strangelet search null results (STAR, NA52, SLIM)" (same source, Appendix, paraphrase layer). The appendix closes with a qualitative restatement quoted verbatim in the snapshot: strangelet formation from a hot heavy-ion "particle furnace" is thermodynamically disfavored, "compared to the likelihood of producing an icecube in a furnace" (same source, Appendix p.10, verbatim).

Note that LSAG's strangelet argument is evidentially distinct from its black-hole argument: it rests on RHIC production-rate data and stability theory, not on the cosmic-ray-survival comparison — though the report's headline conclusion ("no basis for any conceivable threat from the LHC," Conclusions, verbatim) covers strangelets alongside the other three hypothetical objects.

## The objecting position

**Wagner and Sancho (the legal complaint):** the first of the plaintiffs' three destruction theories, as restated by the court, was "the creation of a runaway fusion reaction that would eventually convert all of Earth into a single, large 'strangelet'" (Compl. at ¶13, as restated in [Sancho v. U.S. Department of Energy dismissal order](kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md), "BACKGROUND" section — second-hand: the court's restatement of the complaint, not the complaint itself). The order records that "Plaintiffs do acknowledge, however, that various competing scientific theories exist regarding the outcome of the subatomic collisions to be performed at the LHC" (Compl. at ¶12, as restated in the same source, same section, second-hand).

The contemporaneous NBC News report gives a fuller (though still journalist-mediated) statement of the same claim: "Smashing protons together at high enough energies could create new combinations of quarks ... Sancho and Wagner worry that a nasty combination known as a stable, negatively charged strangelet could theoretically turn everything it touches into strangelets as well" ([Cosmic Log, "Doomsday fears spark lawsuit"](kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md), "The doomsday scenarios raised by Sancho and Wagner include:" — second-hand: Alan Boyle's paraphrase of Wagner and Sancho's position, not a direct quote from either plaintiff).

**Wagner and Sancho's capture counterargument:** the same article records a counterargument the plaintiffs raised against the general cosmic-ray-survival rebuttal (applied by physicists to both black holes and strangelets): "Perhaps cosmic-ray collisions really are creating tiny black holes or strangelets, but those little bits of doomsday zip by too fast to cause any trouble. In the LHC, they say, the bad stuff could hang around long enough to be captured by Earth's gravity and set off a catastrophe" (same source, same section — second-hand: Boyle's paraphrase of the plaintiffs' argument).

## Rebuttals to the objecting position, as reported by the press

These attributions are weaker than the paper-level citations above: the capture note for this source states its bracketed `[summary: ...]` blocks are "capture-time condensations, not article text," so even where a rebuttal is associated with a named physicist, the exact wording is not guaranteed to be Boyle's original text, let alone the physicist's own words.

**Michio Kaku (physicist, quoted by NBC News):** per the snapshot's condensed summary of the article, "the strangelet scenario is a theory with 'no evidence'" ([Cosmic Log](kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md), bracketed summary following the doomsday-scenarios list — second-hand and low-fidelity: a capture-time condensation of Boyle's article, itself reporting Kaku).

**Unnamed physicists (per the same article):** the general cosmic-ray-survival argument is reported as the physicists' rebuttal to the strangelet (and black-hole) scenarios generally, and a specific reply is recorded to the plaintiffs' capture counterargument: "enough such particles should have been captured by neutron stars or gas clouds to leave visible effects, and none are seen" (same source, bracketed summary — second-hand and low-fidelity, attributed to "physicists" generically, not named individuals).

## A methodological complication to the cosmic-ray-survival argument, as applied to strangelets

**Ord, Hillerbrand & Sandberg, relaying Tegmark & Bostrom (2005):** this paper's application section treats "true vacuum and strange matter formation" together (§4.1) as both resting on "the cosmic ray argument" (natural high-energy collisions have already occurred without observed catastrophe). Per this snapshot's per-section paraphrase, the paper notes "Tegmark & Bostrom's (2005) anthropic correction to that argument — that survivorship/observation-selection effects mean Earth's survival so far is weaker evidence for safety than it first appears, revising the RHIC accelerator risk estimate from <2×10⁻⁹/year to <10⁻¹²/year after correction" ([Ord, Hillerbrand & Sandberg (2008)](kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md), §4.1 "True vacuum and strange matter formation" — paraphrase layer, and second-hand as to Tegmark & Bostrom's original result, which is not itself captured in this collection).

This is a distinct line of argument from LSAG's own strangelet case: it targets the cosmic-ray-survival argument (the argument Wagner/Sancho's capture counterargument and the physicists' neutron-star rebuttal both trade in), not LSAG's RHIC-production-rate/thermodynamics argument. Ord, Hillerbrand & Sandberg do not, in the material captured here, extend this anthropic point into a verdict on LSAG's separate thermodynamic-suppression argument for strangelets specifically.

Ord, Hillerbrand & Sandberg's broader methodological claim — that a safety report's stated probability is conditional on its own argument being sound, and that the chance of argument failure can dominate a very-low headline estimate — is developed generally in the paper (§§2–3) and applied to the LHC risk case as a whole in §4.3, not to strangelets alone; see the paper's verbatim conclusion, "our analysis implies that the current safety report should not be the final word in the safety assessment of the LHC" (same source, "Notable inline claims," verbatim).

## What depends on what

- LSAG's "no danger from strangelets" conclusion rests on two largely independent legs: (a) RHIC production data fitting simple thermodynamic/coalescence models, implying strangelet formation is thermodynamically disfavored at LHC heavy-ion energies, and (b) direct null results from dedicated experimental strangelet searches (STAR, NA52, SLIM) — plus five prior theoretical constraints on strangelet stability, per the report's Appendix.
- The cosmic-ray-survival argument — a *different* leg, used explicitly for black holes/vacuum bubbles/monopoles in LSAG's report, and used informally by physicists quoted in press coverage to rebut the strangelet scenario too — rests on the premise that particles produced by cosmic-ray collisions and by collider collisions are physically comparable enough that Earth's (or denser bodies') survival under cosmic-ray bombardment bounds collider risk.
- Wagner/Sancho's capture counterargument attacks that shared premise directly: collider-produced strangelets/black holes might be slow enough to be gravitationally captured, unlike fast cosmic-ray products.
- The physicists' neutron-star/gas-cloud rebuttal (as reported, second-hand) attacks the capture counterargument by extending the survival argument to denser astronomical bodies, where captured dangerous particles would leave visible effects.
- Tegmark & Bostrom's anthropic correction, as relayed by Ord, Hillerbrand & Sandberg, attacks the cosmic-ray-survival argument from a different angle than Wagner/Sancho: not that capture is possible, but that Earth's mere continued existence is weaker evidence for safety than a naive reading suggests, once observer-selection effects are taken into account — this narrows but does not close the safety margin the argument claims (the paper reports a revised bound, not a reversal).
- None of the four sources captured here record LSAG, Giddings & Mangano, or any other safety-review author directly responding to either the capture counterargument or the anthropic correction, as applied specifically to strangelets.

## Gaps in this map

- Tegmark & Bostrom (2005), the primary source for the anthropic correction Ord, Hillerbrand & Sandberg relay, is not captured in this collection.
- The RHIC-era strangelet risk assessments that both LSAG's Appendix and Ord, Hillerbrand & Sandberg's §4.1 draw on or reference (e.g. the earlier Jaffe et al.-type review Ord et al.'s "<2×10⁻⁹/year" figure appears to originate from) are not captured.
- No source captured here records a safety-review response to Wagner/Sancho's capture counterargument or to the anthropic correction specifically in the strangelet context (only the generic, second-hand "physicists" rebuttal reported by NBC News).
- The court in Sancho v. U.S. Department of Energy explicitly did not reach the physics of the strangelet claim, disposing of the case on NEPA jurisdictional grounds; this map therefore has no judicial assessment of the strangelet scenario's merits, only the court's neutral restatement of the plaintiffs' theory.
- This note does not cover the black-hole, magnetic-monopole, or vacuum-bubble branches of the same controversy — see the case-root note (held, as of this writing, outside `kb/lhc/notes/` while concurrent edits are in flight) for the black-hole branch.

---

Sources:

- [LSAG, Review of the Safety of LHC Collisions (2008)](kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md) — evidence: the safety review's dedicated strangelet argument (RHIC thermodynamics, appendix theoretical/experimental backing)
- [Sancho v. U.S. Department of Energy dismissal order (2008)](kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md) — evidence: the court's restatement of the plaintiffs' strangelet destruction theory; the case's jurisdictional (non-physics) disposition
- [Cosmic Log, "Doomsday fears spark lawsuit" (2008)](kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) — evidence: a fuller press account of Wagner/Sancho's strangelet scenario and capture counterargument, and press-reported physicist rebuttals
- [Ord, Hillerbrand & Sandberg, Probing the Improbable (2008)](kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) — evidence: the anthropic-correction complication to the cosmic-ray-survival argument as applied to strange-matter formation, relayed from Tegmark & Bostrom (2005)

