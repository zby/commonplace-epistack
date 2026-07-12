Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-18/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md :: kb/covid/notes/COLLECTION.md (review job id: 18)

Pre-resolved markdown links by target note:

### kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md

Resolved markdown links:
- [Andersen 2020](../sources/andersen-2020-proximal-origin-sars-cov-2.md) -> kb/covid/sources/andersen-2020-proximal-origin-sars-cov-2.md
- [Worobey 2022](../sources/worobey-2022-huanan-market-early-epicenter-covid19.md) -> kb/covid/sources/worobey-2022-huanan-market-early-epicenter-covid19.md
- [Pekar 2022](../sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md) -> kb/covid/sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md
- [Segreto & Deigin 2021](../sources/segreto-deigin-2021-genetic-structure-sars-cov-2-lab-origin.md) -> kb/covid/sources/segreto-deigin-2021-genetic-structure-sars-cov-2-lab-origin.md
- [Bloom et al. 2021](../sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md) -> kb/covid/sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md
- [WHO-China 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md) -> kb/covid/sources/who-2021-global-study-origins-sars-cov-2-china-part.md
- [ODNI 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md) -> kb/covid/sources/odni-2023-updated-assessment-covid-19-origins.md
- [SAGO 2022](../sources/sago-2022-preliminary-report-origins-sars-cov-2.md) -> kb/covid/sources/sago-2022-preliminary-report-origins-sars-cov-2.md
- [Andersen et al. 2020, "Proximal Origin"](../sources/andersen-2020-proximal-origin-sars-cov-2.md) -> kb/covid/sources/andersen-2020-proximal-origin-sars-cov-2.md
- [Worobey et al. 2022](../sources/worobey-2022-huanan-market-early-epicenter-covid19.md) -> kb/covid/sources/worobey-2022-huanan-market-early-epicenter-covid19.md
- [Pekar et al. 2022](../sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md) -> kb/covid/sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md
- [Wade 2021 (Bulletin)](../sources/wade-2021-origin-of-covid-pandoras-box-wuhan.md) -> kb/covid/sources/wade-2021-origin-of-covid-pandoras-box-wuhan.md
- [Bloom, Chan, Relman et al. 2021](../sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md) -> kb/covid/sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md
- [WHO-China joint study 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md) -> kb/covid/sources/who-2021-global-study-origins-sars-cov-2-china-part.md
- [ODNI declassified assessment 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md) -> kb/covid/sources/odni-2023-updated-assessment-covid-19-origins.md
- [WHO SAGO 2022](../sources/sago-2022-preliminary-report-origins-sars-cov-2.md) -> kb/covid/sources/sago-2022-preliminary-report-origins-sars-cov-2.md
- [Whether the furin cleavage site and RBD are evidence of laboratory manipulation](./furin-cleavage-site-and-genomic-features-contested-joint.md) -> kb/covid/notes/furin-cleavage-site-and-genomic-features-contested-joint.md
- [Whether the Huanan market was the pandemic's epicenter or an amplifier](./huanan-market-epicenter-contested-joint.md) -> kb/covid/notes/huanan-market-epicenter-contested-joint.md
- [How the official assessments of COVID-19 origins diverge](./official-assessments-disagree-on-covid-origins.md) -> kb/covid/notes/official-assessments-disagree-on-covid-origins.md

Target note contents (authoritative for this job):
=== note: kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md ===
---
description: Root position map for the COVID-19 origins case — the zoonotic-spillover vs lab-associated-incident hypotheses, who asserts what on what basis, and where the contestation and the missing data sit
type: kb/types/note.md
tags: [covid-case, position-map, case-root]
---

# Whether SARS-CoV-2 arose from zoonotic spillover or a laboratory-associated incident

This is the root sub-question of the COVID-19 origins case: did SARS-CoV-2 enter the human population through a natural zoonotic spillover (an infected animal, plausibly via the wildlife trade and the Huanan market) or through a laboratory-associated incident (accidental infection connected to coronavirus research, e.g. at the Wuhan Institute of Virology)? This note maps the positions and their holders; the argument-level detail lives in the linked companion notes. No position here is asserted in this collection's own voice. This is the case that punishes averaging most visibly: the same body of evidence has produced confident opposite verdicts from serious parties, and even official bodies convened to answer the question disagree with each other — so the map's job is to keep that disagreement structurally distinct, not resolve it. Two framing facts, stated by the parties themselves: several sources agree no direct proof exists for either hypothesis (an identified intermediate animal, or a documented lab progenitor virus), and several agree that data held in China would likely be needed to settle it.

## The zoonotic-spillover scientific case

Three peer-reviewed papers, overlapping in authorship (Kristian Andersen, Michael Worobey, Edward Holmes, Andrew Rambaut, and Robert Garry appear across them — an independence caveat noted in the gaps), assemble the natural-origin case on two evidential tracks:

**Genomic (Andersen et al. 2020, "Proximal Origin"):** "Our analyses clearly show that SARS-CoV-2 is not a laboratory construct or a purposefully manipulated virus" ([Andersen 2020](../sources/andersen-2020-proximal-origin-sars-cov-2.md), headline claim, verbatim). The paper argues the receptor-binding domain and the furin cleavage site are consistent with natural evolutionary mechanisms, while explicitly hedging: "it is currently impossible to prove or disprove the other theories of its origin described here" (same, Conclusion, verbatim). It addresses only whether the genome shows deliberate engineering, not the broader accidental-lab-incident question.

**Epidemiological (Worobey et al. 2022):** spatial analysis of the earliest December-2019 cases finds them "geographically centered on this market" — clustering that the paper reports holds even for the 120 cases with no known market link — and SARS-CoV-2-positive environmental samples "spatially associated with vendors selling live mammals" ([Worobey 2022](../sources/worobey-2022-huanan-market-early-epicenter-covid19.md), abstract, verbatim). The paper is explicit it lacks direct animal-virus confirmation: "we do not have access to any live animal samples" (same, Discussion, verbatim).

**Molecular-clock (Pekar et al. 2022):** argues early genomic diversity (lineages A and B) reflects "at least two separate cross-species transmission events into humans," the first around 18 November 2019, concluding "the most probable explanation... involves zoonotic jumps from as-yet undetermined, intermediate host animals at the Huanan market" ([Pekar 2022](../sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md), abstract and Discussion, verbatim).

The market-epicenter joint has its own companion note; the intermediate host is unidentified in all three papers.

## The laboratory-associated-incident case

The captured lab-hypothesis sources argue **non-exclusion** — that a lab origin cannot be ruled out — rather than claiming direct proof:

**Segreto & Deigin 2021 (BioEssays):** the title states the position — "The genetic structure of SARS-CoV-2 does not rule out a laboratory origin." The paper argues the furin cleavage site and the pangolin-matched receptor-binding domain "could result from site-directed mutagenesis, a procedure that does not leave a trace" ([Segreto & Deigin 2021](../sources/segreto-deigin-2021-genetic-structure-sars-cov-2-lab-origin.md), abstract, verbatim), and directly rebuts specific claims in Andersen et al. 2020 (see the furin-cleavage-site companion note). Its stated bottom line: "an artificial origin of SARS-CoV-2 is not a baseless conspiracy theory... researchers have the responsibility to consider all possible causes" (same, Conclusions, verbatim).

**Wade 2021 (Bulletin of the Atomic Scientists):** a long-form essay laying out the lab-leak-plausibility argument (furin cleavage site, gain-of-function research context at the WIV). Captured under the copyrighted-content treatment (short quotes + summary); its detailed argument belongs in the lab-hypothesis companion note.

## The "investigate both, adjudicate neither" position

**Bloom, Chan, Relman et al. 2021 (Science letter, 18 scientists):** "Theories of accidental release from a lab and zoonotic spillover both remain viable... We must take hypotheses about both natural and laboratory spillovers seriously until we have sufficient data" ([Bloom et al. 2021](../sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md), full text, verbatim). Notably, several signatories (Worobey, Baric) later co-authored or are associated with zoonotic-side work — the letter is a call for investigation, not a lab-origin endorsement. The letter also levels a specific critique at the WHO-China report: "the two theories were not given balanced consideration. Only 4 of the 313 pages of the report and its annexes addressed the possibility of a laboratory accident" (same, verbatim) — a source-to-source critique mapped in the assessments companion note.

## The official assessments — themselves divided

- **WHO-China joint study 2021:** ranked four pathways, judging an intermediate-host pathway "likely to very likely" and "a laboratory origin of the pandemic... extremely unlikely" ([WHO-China 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md), Possible pathways, verbatim). Caveats the report states itself: a 28-day mission window, no firm conclusion on the market's role, and — visible in its own text — it proposed active follow-up study only for the three non-lab pathways, and scoped the lab pathway to accidental incident only ("deliberate... has been ruled out by other scientists").
- **US ODNI declassified assessment (2021/2023):** "the IC remains divided... All agencies assess that two hypotheses are plausible: natural exposure to an infected animal and a laboratory-associated incident" — four elements plus the National Intelligence Council at low confidence for natural exposure, one element at moderate confidence for a lab-associated incident, three unable to coalesce ([ODNI 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md), Key Takeaways, verbatim). Critical provenance point: the declassified text does **not** name which agencies hold which view — the widely-reported "FBI and DOE lean lab" attribution is from other reporting, not this primary document.
- **WHO SAGO 2022:** "there has not been any new data made available to evaluate the laboratory as a pathway... recommends further investigations into this and all other possible pathways" ([SAGO 2022](../sources/sago-2022-preliminary-report-origins-sars-cov-2.md), executive summary, verbatim) — and SAGO itself was not unanimous: three named members dissented from including further lab-pathway study, holding that the 2021 "extremely unlikely" conclusion still stood (same, §3.2 footnote, verbatim).

## What depends on what

Unlike the black-hole case (a single safety-argument dependency chain) or the egg case (dueling evidence syntheses over one relationship), this case has **two largely parallel evidential structures that each side reads differently**, plus an institutional layer that is itself split, plus a shared missing-data problem:

- The **genomic track** (furin cleavage site, receptor-binding domain, engineering signatures) is read by Andersen as consistent with natural origin and by Segreto-Deigin as equally consistent with lab manipulation — the same features, opposite readings. This is the sharpest contested joint (its own companion note).
- The **epidemiological track** (early cases and positive samples clustering at the Huanan market) is read by Worobey/Pekar as evidence of a market-based zoonotic origin, and by lab-hypothesis proponents as potentially reflecting ascertainment/surveillance patterns and the market's central location — plus the WIV's presence in the same city.
- The **institutional track** does not resolve the split: WHO-China said "extremely unlikely," the US IC is "divided," SAGO says the lab pathway is unevaluated for lack of data — three official bodies, three different postures on the same pathway.
- Everyone converges on one thing: the direct evidence that would settle it (an identified intermediate host, or a documented lab progenitor virus and biosafety records) does not exist in the captured public record, and access to data held in China is repeatedly named as the bottleneck.

## Gaps in this map

- **Source-count asymmetry is a capture fact, not a debate fact:** three peer-reviewed zoonotic-track papers are captured versus one peer-reviewed lab-track paper (Segreto-Deigin) plus one essay (Wade). This reflects what was captured in a first pass, not the relative weight of the two positions; the lab-hypothesis peer-reviewed literature and the zoonotic side's later work are both under-captured.
- Key primary documents are uncaptured: the DEFUSE grant proposal, the raccoon-dog metagenomic reanalyses of the market samples (Crits-Christoph / Débarre et al. 2023), the WIV virus-database removal, and any Chinese-side raw data.
- The corrections/errata issued to both Worobey 2022 and Pekar 2022 are noted in their snapshots but not captured or assessed.
- The structured adversarial debates (e.g. the Rootclaim/Miller–Rasmussen debate) and the DRASTIC open-source investigators, both named in this case's `COLLECTION.md` as parties, are not yet mapped.
- Author-independence is under-examined: the overlap of authors across Andersen 2020 / Worobey 2022 / Pekar 2022, and the shared reliance on the same Huanan-market environmental-sample dataset across multiple analyses, is the correlated-evidence problem this case's contract flags — noted here, not yet worked.

---

Sources:

- [Andersen et al. 2020, "Proximal Origin"](../sources/andersen-2020-proximal-origin-sars-cov-2.md) — evidence: the genome-not-engineered argument and its own hedge
- [Worobey et al. 2022](../sources/worobey-2022-huanan-market-early-epicenter-covid19.md) — evidence: the market-epicenter spatial argument
- [Pekar et al. 2022](../sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md) — evidence: the two-introductions molecular-clock argument
- [Segreto & Deigin 2021](../sources/segreto-deigin-2021-genetic-structure-sars-cov-2-lab-origin.md) — evidence: the genome-does-not-rule-out-lab argument and rebuttal of Andersen
- [Wade 2021 (Bulletin)](../sources/wade-2021-origin-of-covid-pandoras-box-wuhan.md) — evidence: the lab-leak-plausibility essay
- [Bloom, Chan, Relman et al. 2021](../sources/bloom-et-al-2021-investigate-origins-of-covid-19-letter.md) — evidence: the both-viable, investigate-both position and the WHO-report imbalance critique
- [WHO-China joint study 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md) — evidence: the "extremely unlikely" lab ranking and its scoping/caveats
- [ODNI declassified assessment 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md) — evidence: the divided US intelligence assessment; agencies unnamed in the primary text
- [WHO SAGO 2022](../sources/sago-2022-preliminary-report-origins-sars-cov-2.md) — evidence: the lab-pathway-unevaluated finding and SAGO's own internal dissent

Relevant Notes:

- [Whether the furin cleavage site and RBD are evidence of laboratory manipulation](./furin-cleavage-site-and-genomic-features-contested-joint.md) — the genomic-track contested joint (the sharpest joint named above)
- [Whether the Huanan market was the pandemic's epicenter or an amplifier](./huanan-market-epicenter-contested-joint.md) — the epidemiological-track contested joint
- [How the official assessments of COVID-19 origins diverge](./official-assessments-disagree-on-covid-origins.md) — the full institutional-layer map compressing into this root's "official assessments" section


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
=== PAIR REVIEW START: kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md :: kb/covid/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md :: kb/covid/notes/COLLECTION.md ===
