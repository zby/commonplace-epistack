Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-17/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/covid/notes/official-assessments-disagree-on-covid-origins.md :: kb/covid/notes/COLLECTION.md (review job id: 17)

Pre-resolved markdown links by target note:

### kb/covid/notes/official-assessments-disagree-on-covid-origins.md

Resolved markdown links:
- [WHO-China 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md) -> kb/covid/sources/who-2021-global-study-origins-sars-cov-2-china-part.md
- [Bloom et al. 2021](../sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md) -> kb/covid/sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md
- [ODNI 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md) -> kb/covid/sources/odni-2023-updated-assessment-covid-19-origins.md
- [ODNI 2021](../sources/odni-2021-unclassified-summary-covid-19-origins.md) -> kb/covid/sources/odni-2021-unclassified-summary-covid-19-origins.md
- [SAGO 2022](../sources/sago-2022-preliminary-report-origins-sars-cov-2.md) -> kb/covid/sources/sago-2022-preliminary-report-origins-sars-cov-2.md
- [WHO-China joint study 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md) -> kb/covid/sources/who-2021-global-study-origins-sars-cov-2-china-part.md
- [Bloom, Chan, Relman et al. 2021](../sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md) -> kb/covid/sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md
- [ODNI declassified assessment 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md) -> kb/covid/sources/odni-2023-updated-assessment-covid-19-origins.md
- [ODNI unclassified summary 2021](../sources/odni-2021-unclassified-summary-covid-19-origins.md) -> kb/covid/sources/odni-2021-unclassified-summary-covid-19-origins.md
- [WHO SAGO 2022](../sources/sago-2022-preliminary-report-origins-sars-cov-2.md) -> kb/covid/sources/sago-2022-preliminary-report-origins-sars-cov-2.md
- [Whether SARS-CoV-2 arose from zoonotic spillover or a laboratory-associated incident](whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md) -> kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md
- [Whether the furin cleavage site and RBD are evidence of laboratory manipulation](furin-cleavage-site-and-genomic-features-contested-joint.md) -> kb/covid/notes/furin-cleavage-site-and-genomic-features-contested-joint.md
- [Whether the Huanan market was the pandemic's epicenter or an amplifier](huanan-market-epicenter-contested-joint.md) -> kb/covid/notes/huanan-market-epicenter-contested-joint.md

Target note contents (authoritative for this job):
=== note: kb/covid/notes/official-assessments-disagree-on-covid-origins.md ===
---
description: Maps four institutional COVID-19 origins assessments (WHO-China 2021, the Bloom et al. critique, US ODNI 2021/2023, WHO SAGO 2022) that disagree and are each internally hedged or split
type: kb/types/note.md
tags: [covid-case, position-map, official-assessments]
---

# How the official assessments of COVID-19 origins diverge

The institutional layer of this case is not a single "official view" — it is four separately convened bodies producing four different postures on the same question, each hedged or internally divided in its own way, and a source-to-source critique arguing one of them was structurally imbalanced. This note maps those four postures side by side without collapsing them into a consensus that does not exist in the captured record. It complements the case-root note's brief institutional-track paragraph with the full attribution, verbatim wording, and provenance nuances each assessment carries.

## The WHO-China joint study 2021: a four-pathway ranking with lab "extremely unlikely"

The joint WHO-China team ranked four introduction pathways: "In summary, the joint team considered the following ranking of potential introduction pathways, from very likely to extremely unlikely: (1) through an intermediate host; (2) direct zoonotic introduction; (3) introduction through cold/food chain; and (4) introduction resulting from a laboratory incident" ([WHO-China 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md), "Possible pathways of emergence," verbatim). Per-pathway, the report states the intermediate-host pathway "was considered to be likely to very likely" and, on the laboratory pathway, concludes: "a laboratory origin of the pandemic was considered to be extremely unlikely" (same, per-pathway assessments, verbatim).

The report scopes the laboratory pathway narrowly and states this scoping itself: "We did not consider the hypothesis of deliberate release or deliberate bioengineering of SARS-CoV-2 for release, the latter has been ruled out by other scientists following analyses of the genome" (same, laboratory-incident-pathway subsection, verbatim) — i.e. the "extremely unlikely" verdict covers accidental exposure only; deliberate engineering is treated as already excluded on the say-so of unnamed other scientists, not evaluated by this team itself.

The report states its own caveats. The on-the-ground mission was short: "a joint study was conducted over a 28-day period from 14 January to 10 February 2021" (same, report's own caveats, verbatim). It declines to draw a firm conclusion about the Huanan market specifically: "No firm conclusion therefore about the role of the Huanan Market can be drawn" (same, verbatim).

A structural asymmetry is visible in the report's own forward-looking recommendations, though this observation is at the paraphrase layer — grounded in the capturing agent's own-words summary of the report's recommendations section, not a single verbatim sentence of the report itself: follow-up field studies were proposed only for the three non-lab pathways (zoonotic, intermediate-host, cold-chain), while the laboratory pathway's only forward-looking recommendation was "regular administrative and internal review of high-level biosafety laboratories worldwide" and "follow-up of new evidence supplied around possible laboratory leaks" — not the same kind of active investigative programme proposed for the other three ([WHO-China 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md), report's own caveats and limitations, paraphrase of the recommendations pattern with embedded verbatim quotes).

## Bloom et al. 2021: a source-to-source critique of the WHO-China report's balance

The 18-scientist Science letter does not dispute the WHO-China team's stated conclusions but argues the report gave them unequal scrutiny: "the two theories were not given balanced consideration. Only 4 of the 313 pages of the report and its annexes addressed the possibility of a laboratory accident" ([Bloom et al. 2021](../sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md), full text, verbatim). This is a source-to-source critique — one captured document characterizing another — attributed here to the letter's 18 signatories (Bloom, Chan, Baric, Relman, and others), not to this collection. The same letter also names WHO's own Director-General as sharing this concern: "WHO Director-General Tedros Ghebreyesus commented that the report's consideration of evidence supporting a laboratory accident was insufficient and offered to provide additional resources to fully evaluate the possibility" (same, verbatim) — a claim this note attributes to the letter's characterization of Tedros's remarks, not to a Tedros primary-source capture (the WHO-China snapshot itself notes Tedros's separate press statement is not captured in this collection).

## US ODNI (2021 unclassified summary / 2023 declassified): the intelligence community itself divided

ODNI's headline finding is explicit division, not a ranking: "After examining all available intelligence reporting and other information, though, the IC remains divided on the most likely origin of COVID-19. All agencies assess that two hypotheses are plausible: natural exposure to an infected animal and a laboratory-associated incident" ([ODNI 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md), Key Takeaways, verbatim). The document breaks the division down structurally:

> "Four IC elements and the National Intelligence Council assess with low confidence that the initial SARS-CoV-2 infection was most likely caused by natural exposure to an animal infected with it or a close progenitor virus... One IC element assesses with moderate confidence that the first human infection with SARS-CoV-2 most likely was the result of a laboratory-associated incident, probably involving experimentation, animal handling, or sampling by the Wuhan Institute of Virology... Analysts at three IC elements remain unable to coalesce around either explanation without additional information, with some analysts favoring natural origin, others a laboratory origin, and some seeing the hypotheses as equally likely."
> ([ODNI 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md), Key Takeaways, verbatim)

On two adjacent questions the IC does converge: "We judge the virus was not developed as a biological weapon" (same, verbatim), and on genetic engineering, "Most agencies also assess with low confidence that SARS-CoV-2 probably was not genetically engineered; however, two agencies believe there was not sufficient evidence to make an assessment either way" (same, verbatim).

**Provenance point, stated explicitly because it is easy to misread:** this declassified text does not name which agencies hold which view. It refers throughout only to "IC elements" and "the National Intelligence Council." The widely-reported claim that the FBI and Department of Energy are the elements leaning toward a lab-associated origin is media reporting, not a proposition sourced to this ODNI document — this note does not assert that attribution, and the snapshot's own capture note flags the same gap: "this declassified text does NOT name which specific agencies (e.g. FBI, Department of Energy) hold the 'moderate confidence lab-associated' or 'low confidence natural' views... agency-specific attribution reported in press coverage... comes from other reporting, not from this document" ([ODNI 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md), Notes on capture, paraphrase of the capture agent's cross-check, grounded in the snapshot's own-words layer).

**The 2021 and 2023 texts are the same underlying assessment at two declassification depths, not two independent assessments.** The October 2021 unclassified summary reproduces, word for word, what later became the "Key Takeaways" section of the June 2023 fuller declassification: compare "the IC remains divided on the most likely origin of COVID-19..." in [ODNI 2021](../sources/odni-2021-unclassified-summary-covid-19-origins.md) (full text, verbatim) against the identical passage in [ODNI 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md) (Key Takeaways, verbatim). Both snapshots' own capture notes independently confirm this identity — the 2023 release is a deeper declassification of the same mid-2021 assessment (based on information through August 2021 per its own Scope Note), not a freshly updated 2023 judgment. This equivalence is a paraphrase-layer proposition, grounded in the two snapshots' own-words capture notes, not a verbatim line from either primary document.

## WHO SAGO 2022: no new lab-pathway data, and an internal three-member dissent

SAGO's 2022 preliminary report states plainly that nothing new has come in on the lab pathway: "The SAGO notes that there has not been any new data made available to evaluate the laboratory as a pathway of SARS-CoV-2 into the human population and recommends further investigations into this and all other possible pathways" ([SAGO 2022](../sources/sago-2022-preliminary-report-origins-sars-cov-2.md), executive summary, verbatim). This is neither an affirmation nor a retraction of the WHO-China team's "extremely unlikely" verdict — it is a statement that the pathway remains open for lack of data to evaluate it either way, alongside a recommendation to investigate "all other possible pathways" too.

SAGO's own membership was not unanimous on even that much. A footnote records a named three-member dissent: "It is noted that three members of SAGO (Dr Vladimir Dedkov, Dr Carlos Morel, Professor Yungui Yang) do not agree with the inclusion of further studies evaluating the possibility of introduction of SARS-CoV-2 to the human population through a laboratory incident in this preliminary report due to the fact that from their viewpoint, there is no new scientific evidence to question the conclusion of the WHO-convened global study of origins of SARS-CoV-2: China Part mission report published in March 2021" ([SAGO 2022](../sources/sago-2022-preliminary-report-origins-sars-cov-2.md), §3.2 footnote, verbatim). This is attributed by name to Dedkov, Morel, and Yang, not to SAGO as a body: their position is that the March 2021 WHO-China "extremely unlikely" conclusion already stood and did not need reopening absent new evidence, against the majority of SAGO that favored keeping the lab pathway under active consideration.

## What depends on what

- These four postures do not average into a consensus: WHO-China calls the lab pathway "extremely unlikely"; the US IC calls both hypotheses "plausible" and is internally split three ways; SAGO says the lab pathway is presently unevaluable for lack of data, while a named minority within SAGO holds that WHO-China's "extremely unlikely" already settled the question for lack of new evidence. Reading any one of these as "the" official assessment misrepresents the other three.
- The Bloom et al. critique targets WHO-China's *process* (page-count imbalance, scope), not its stated numeric conclusion — it is a claim about how the report was built, sitting alongside, not replacing, WHO-China's own verdict.
- The ODNI 2021/2023 relationship shows that apparent independent confirmation across two dated releases can be the same underlying assessment declassified twice — a reader treating the 2021 and 2023 documents as two separate corroborating judgments would be double-counting one text.
- Each institutional body's caveats gate how far its headline conclusion should be read: WHO-China's 28-day mission window and "no firm conclusion" on the market bound its scope; ODNI's own text says a more definitive judgment needs either an identified natural-contact pathway or documented evidence a Wuhan lab held SARS-CoV-2 or a close progenitor before December 2019; SAGO frames its entire 2022 report as "preliminary... not yet complete."
- Agency-level attribution within the ODNI assessment (e.g. which specific agency holds the moderate-confidence lab view) is a gap the primary document itself leaves open — filling it requires second-hand reporting this note does not adopt.

## Gaps in this map

- WHO Director-General Tedros's own press remarks about the WHO-China report's lab-hypothesis coverage are referenced second-hand inside the Bloom et al. letter (see above) but are not independently captured in this collection as a primary source — the WHO-China snapshot's own capture note flags this explicitly.
- No later SAGO report (a final or updated report beyond the June 2022 preliminary one) is captured here; the 2022 report explicitly frames itself as a work in progress, so this map may already be stale relative to SAGO's subsequent output.
- No post-2023 IC or agency-specific update (e.g. any individual agency's later public confidence-level restatement) is captured; the ODNI 2023 declassification is itself based on information only through August 2021 per its own Scope Note, so this institutional map is not current to any post-2021 evidence the agencies may have since weighed.
- The WHO-China report's Annexes A-E (detailed epidemiological, genomic, and animal-testing data) and most of SAGO's section 3.2 evidence tables were not read in the capture pass behind this note's source snapshots — the pathway rankings and headline conclusions are captured, but the underlying data tables that would let a reader independently check them are not.
- This note does not map the structured non-institutional adversarial debates (e.g. Rootclaim/Miller–Rasmussen) or the DRASTIC investigators' assessments against these institutional postures — that comparison, if made, belongs in a separate note.

---

Sources:

- [WHO-China joint study 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md) — evidence: the four-pathway ranking, the "extremely unlikely" lab verdict and its scoping, and the report's own caveats
- [Bloom, Chan, Relman et al. 2021](../sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md) — evidence: the page-count-imbalance critique of the WHO-China report
- [ODNI declassified assessment 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md) — evidence: the divided-IC breakdown and the agency-attribution provenance gap
- [ODNI unclassified summary 2021](../sources/odni-2021-unclassified-summary-covid-19-origins.md) — evidence: confirms the 2021 and 2023 releases share identical Key Takeaways text
- [WHO SAGO 2022](../sources/sago-2022-preliminary-report-origins-sars-cov-2.md) — evidence: the lab-pathway-unevaluated finding and the named three-member internal dissent

Relevant Notes:

- [Whether SARS-CoV-2 arose from zoonotic spillover or a laboratory-associated incident](whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md) — case-root note this expands on; its "official assessments" section is the compressed version of this map
- [Whether the furin cleavage site and RBD are evidence of laboratory manipulation](furin-cleavage-site-and-genomic-features-contested-joint.md) — sibling note: the genomic-track contested joint, including the institutional layer's narrower "was it engineered" sub-question
- [Whether the Huanan market was the pandemic's epicenter or an amplifier](huanan-market-epicenter-contested-joint.md) — sibling note: the epidemiological-track contested joint this institutional map's Huanan-market caveats (WHO-China's "no firm conclusion") bear on


Requested review criteria (authoritative for this job):
=== criterion: kb/covid/notes/COLLECTION.md ===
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
# Writing conventions for kb/covid/notes/ (dialectical/evidential contract)

## Text contract and neutrality goal

This collection is the casebook for the COVID-19 origins case: the contested question of whether SARS-CoV-2 originated from a zoonotic spillover (e.g. at the Huanan market) or a laboratory-associated incident (e.g. connected to the Wuhan Institute of Virology), and the dueling lines of genomic, epidemiological, and circumstantial evidence each side marshals.

This collection uses Commonplace's dialectical/evidential text-contract profile. It is neither `kb/notes/`'s theoretical profile nor `kb/reference/`'s descriptive profile: those are first-person-committed collections whose quality bar is "is this claim true?" This collection's quality bar is **does this note faithfully represent the state of contestation, with every position sourced and attributed?** It is not "is this claim true?" and not "do I still believe this?" — it is a stance-neutral map of a live public disagreement, deliberately refusing to average the disagreement away or resolve it inside this collection. Few controversies punish averaging as visibly as this one: the same body of evidence has produced confident, opposite public verdicts (e.g. competing structured analyses from Rootclaim-style adversarial collaborations and independent virologists), and the value of a casebook here is keeping that disagreement structurally visible rather than laundered into one confident answer.

In discourse terms this is *report* mode with **mandatory evidentiality**: every proposition here is an assertion about an assertion (who said what, on what basis), not a first-person argument. If a note starts asserting on its own authority — even implicitly, by omitting who holds a position — it has drifted out of this collection's contract.

Adjudicating which origin hypothesis is actually correct is explicitly **out of scope for this collection**. If that ever happens for this case, it is a separate, clearly labeled downstream layer — not something folded into a casebook note.

## Title convention

**Topical titles, not claim titles.** Unlike `kb/notes/` (claim-as-title: "since [title] reads naturally as prose"), a title here names a sub-question or a position-holder's stance as a topic, not an assertion this collection itself is making. A casebook node must not assert.

- Good: "Whether the furin cleavage site is evidence of laboratory manipulation", "The market-centered phylogenetic case for zoonotic origin", "DRASTIC's case for a WIV-associated leak"
- Avoid: "SARS-CoV-2 originated in a laboratory" — that phrasing asserts a verdict in the collection's own voice, even if it accurately summarizes one party's position. Attribute it instead: title the note by the topic, and attribute the verdict to its holder in the body.

## Attribution requirement (mandatory evidentiality)

Every proposition in this collection must carry, as structure, not prose color:

1. **An attributed asserter** — who holds this position (a named individual, institution, or paper — e.g. "the WHO-China joint study", "Alina Chan", "the Rootclaim debate position"), kept separate from any judgment about whether the position is correct. Party/position attribution is what lets the map stay neutral: "asserted by [proponent of zoonotic origin]" and "asserted by [proponent of lab origin]" sit side by side without either being the note's own voice.
2. **A source-span citation** — a pointer at the exact passage the proposition rests on, not just a link to the source file as a whole, so a reader (or a review pass) can verify the cited passage still says what the proposition claims it says.

On citation granularity — **adopt the convention proven on the black-hole and egg cases** (see `kb/notes/citation-granularity-is-capped-by-capture-fidelity.md`). Every attributed proposition carries three parts:

1. **File-level link** to the snapshot in `../sources/`, plus
2. **A prose locator** — the section/heading (or the source's own section number, figure, or paragraph) the proposition rests on, plus
3. **A grounding-layer marker** — *verbatim* (quote it, only when the snapshot carries it verbatim); *paraphrase layer* (grounded in the snapshot's own-words summary — say so, no quotation marks; the authoritative text is the sibling artifact); or *second-hand* (the captured text is itself another party's restatement — name the intermediary).

This case makes the second-hand and correlated-evidence problems especially acute: an intelligence assessment characterizing classified evidence, a journalist relaying a scientist's private message, or three "independent" analyses reusing the same Huanan-market metagenomic dataset are each a fidelity or independence hazard the citation must expose rather than hide. Capture load-bearing passages into a snapshot's verbatim layer at ingest time; citation granularity downstream is capped by capture fidelity, not link syntax.

## Review

For collection-conformance review, treat the following as the operative test. Structural checks owned by the note type or deterministic validator are out of scope.

- The title is topical or explicitly names a position holder; it does not state a verdict in the collection's own voice.
- Every substantive proposition names the person, institution, document, or party asserting it. Synthesis, dependency, and gap sections receive the same scrutiny as position summaries. **Proximity to a citation does not confer attribution.** A sentence that characterizes an argument's strength, sufficiency, or fate — "narrows but does not close," "answers the objection," "conceded the point," "rather than settled in their favor" — is the collection's own voice whenever those words are the note's rather than the cited passage's, however well-cited the neighbouring sentence is. Do not accept the charitable reading that such a gloss merely "restates" or "is grounded in" the adjacent source: ask whether the cited passage itself performs that evaluation. If it does not, the bullet is unmet. An unavoidable analytical observation must be explicitly labelled as the note's own.
- Every evidential citation points to a file under this case's `sources/` and carries a prose locator plus an accurate grounding-layer marker (`verbatim`, `paraphrase layer`, or `second-hand`). A casebook note, root note, or workshop artifact may orient navigation but may not enter the evidence chain as a source.
- Competing positions are represented with comparable interpretive care. Do not demand equal word counts, and do not settle for counting headings — one heading per side can still be asymmetric. **Judge by evidential grade:** weaker-grade material (a press-reported rebuttal, a second-hand restatement, an institutional press quote) placed *inside* a position's own section borrows that section's authority and inflates the side it favours; grade-mixed material belongs in its own marked section. Also flag loaded evaluative vocabulary, an objection paraphrased more weakly than its source, and a favored position presented as the unmarked frame.
- The note preserves uncertainty, evidence-independence, and provenance boundaries. It does not silently upgrade a paraphrase to a quotation, a second-hand report to a primary assertion, correlated analyses to independent evidence, or an attributed confidence judgment to the collection's own confidence.

## Maintenance semantics

The maintenance question for a note here is **"is this still an accurate map of the debate?"** — not "do I still believe this?" A note goes stale when:

- the attribution stops matching what the party actually asserts (they've since restated, retracted, or updated their position — this case in particular has seen public position changes as new evidence and declassified assessments emerged), or
- a new sourced position emerges that the current map doesn't represent.

A note does *not* go stale because a maintainer's personal view of the origin question changed, or because one position currently has more institutional or public support. Adjudicating which position is winning is exactly the kind of judgment this collection does not perform — that would show up (if it shows up anywhere) in the separate downstream assessment layer, not as a maintenance trigger here.

## Link grammar (provisional — first cut, expected to change)

This section is deliberately unfinished. A polished dialectical/argument-mapping link vocabulary (`supports`, `rebuts`, `undercuts`, `is-evidence-for`, `depends-on`, `correlated-with`/`independent-of` in the Toulmin/IBIS tradition) is a candidate worth watching here too — this case in particular has correlated-evidence clusters (e.g. multiple analyses reusing the same underlying market-sample dataset) where an `independent-of`/`correlated-with` distinction could matter a lot for how much weight a cluster of "independent" citations should carry — but it is **not decided**. Do not invent or adopt a full label ontology before the first worked case has actually needed it; grow the vocabulary from demonstrated need, the same way Commonplace's own collections do (collection-owned link semantics).

Until then:

- Use Commonplace's ordinary link mechanics (inline for strongest commitment with a connective word, footer for labelled links: `- [title](path) — label: context phrase`).
- Prefer plain, self-explanatory labels over inventing new ones (e.g. `see-also`, or a plain-language footer phrase describing the relationship) until a real recurring need justifies a typed label.
- If this case's first worked notes reveal that a `depends-on` or `contradicts`-style edge is genuinely load-bearing, propose it locally here first, use it, and log it to `backlog-to-commonplace.md` as a type/instruction gap once it has proven itself — don't presuppose the vocabulary now.

## Types

Plain `note` type only (`kb/types/note.md`). No new type or schema is introduced by this contract — the dialectical/evidential requirements above (attribution, source-span citation, topical titling) are conventions enforced by this `COLLECTION.md`, not by frontmatter schema, until a worked case demonstrates a need for more structure.

## Outbound links

Scan `../sources/` (this case's captured material) for citation targets, and the global `kb/notes/` for transferable methodology this casework might already rely on. Case namespaces are isolated — do not link into `kb/lhc/` or `kb/eggs/`. Do not link into `kb/work/` or `kb/instructions/`.

## What does NOT belong here

- Captured source material → `../sources/`
- A verdict on which origin hypothesis is actually correct → out of scope for this collection entirely; a separate, labeled downstream layer if it ever exists
- Material for the black-hole or egg/cholesterol cases → their own case namespace
- Transferable claims about KB methodology this casework surfaces → global `kb/notes/` (and log the need in `backlog-to-commonplace.md` if it's framework-relevant)


Output template:
=== PAIR REVIEW START: kb/covid/notes/official-assessments-disagree-on-covid-origins.md :: kb/covid/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/covid/notes/official-assessments-disagree-on-covid-origins.md :: kb/covid/notes/COLLECTION.md ===
