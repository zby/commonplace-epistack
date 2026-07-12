Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-16/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/covid/notes/huanan-market-epicenter-contested-joint.md :: kb/covid/notes/COLLECTION.md (review job id: 16)

Pre-resolved markdown links by target note:

### kb/covid/notes/huanan-market-epicenter-contested-joint.md

Resolved markdown links:
- [Worobey et al. 2022](../sources/worobey-2022-huanan-market-early-epicenter-covid19.md) -> kb/covid/sources/worobey-2022-huanan-market-early-epicenter-covid19.md
- [Pekar et al. 2022](../sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md) -> kb/covid/sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md
- [WHO-China joint study 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md) -> kb/covid/sources/who-2021-global-study-origins-sars-cov-2-china-part.md
- [Whether SARS-CoV-2 arose from zoonotic spillover or a laboratory-associated incident](./whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md) -> kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md
- [Whether the furin cleavage site and RBD are evidence of laboratory manipulation](./furin-cleavage-site-and-genomic-features-contested-joint.md) -> kb/covid/notes/furin-cleavage-site-and-genomic-features-contested-joint.md

Target note contents (authoritative for this job):
=== note: kb/covid/notes/huanan-market-epicenter-contested-joint.md ===
---
description: The Huanan-market epidemiological/spatial argument for a market-centered pandemic origin, its own hedges, and the WHO-China report's non-conclusion — a contested joint in the zoonotic case
type: kb/types/note.md
tags: [covid-case, huanan-market, market-epicenter, correlated-evidence]
---

# Whether the Huanan market was the pandemic's epicenter or an amplifier

This note maps a specific contested joint inside the zoonotic-spillover case: the epidemiological/spatial argument, made by Worobey et al. 2022 and supported by Pekar et al. 2022, that the Huanan Seafood Wholesale Market was the pandemic's geographic point of origin — versus the reading, visible in the sources' own hedges rather than in a named opposing paper, that market-centered case clustering could instead reflect early ascertainment bias or community amplification rather than a true point source. It is a sub-question of the root note's epidemiological track. No position here is asserted in this collection's own voice; the market's role is left genuinely unresolved by the captured sources themselves, including the paper arguing for it.

## Worobey et al. 2022's spatial-epicenter argument

The paper's central empirical move is a kernel-density spatial analysis of the December-2019 case set from the WHO-China mission report. Its headline finding is that this clustering holds even for cases with no reported link to the market:

> "Using all 155 December 2019 cases, the location of the Huanan market lies within the highest density contour that contains 1% of the probability mass... For a KDE estimated using the 120 cases with no known linkage to the market, the market remains within the highest density 1% contour."

([Worobey et al. 2022](../sources/worobey-2022-huanan-market-early-epicenter-covid19.md), Results, "Early cases lived near to and centered on the Huanan market" subsection, verbatim.)

The abstract states the same finding at summary level plus the internal-market evidence: "We show the earliest known COVID-19 cases from December 2019, including those without reported direct links, were geographically centered on this market... within the market, SARS-CoV-2-positive environmental samples were spatially associated with vendors selling live mammals" ([Worobey et al. 2022](../sources/worobey-2022-huanan-market-early-epicenter-covid19.md), Abstract, verbatim).

**The paper's own anti-ascertainment-bias reasoning.** Worobey et al. anticipate the objection that market-centered clustering could simply reflect where investigators looked hardest (i.e., cases were found near the market because contact-tracing started from known market workers, not because the market was the true source). Their counter-argument, in the snapshot's own-words rendering of the paper's reasoning: workers' formal market link was defined by *workplace*, while the unlinked cases' geographic proximity reflects *residence* — and residence-based clustering is not the pattern contact-tracing bias from market workers would be expected to produce ([Worobey et al. 2022](../sources/worobey-2022-huanan-market-early-epicenter-covid19.md), Results, spatial-clustering discussion, paraphrase-layer — grounded in the snapshot's own-words summary of the paper's reasoning, not a verbatim quote of this specific argument).

**The paper's own explicit limitation.** Worobey et al. are explicit that the spatial argument stops short of a virological chain of custody: "we do not have access to any live animal samples from relevant species" ([Worobey et al. 2022](../sources/worobey-2022-huanan-market-early-epicenter-covid19.md), Discussion, verbatim). No animal has been identified as an infected intermediate host; the argument is geographic and statistical, not a documented animal-to-human transmission event.

## Pekar et al. 2022's supporting molecular claim

Pekar et al.'s two-introductions argument (see the root note's epidemiological-track summary) includes a claim that reinforces Worobey's spatial case for lineage A specifically — the lineage that is genetically closer to bat sarbecoviruses but was not the lineage that predominated among documented market-linked cases:

The paper reports that a companion analysis (Worobey et al. 2022) found the two earliest lineage-A cases to be geographically closer to the Huanan market than expected by chance, despite having no documented link to it — offered by Pekar et al. as independent, non-genomic corroboration of a market-associated origin for lineage A as well as lineage B ([Pekar et al. 2022](../sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md), "Separate introductions of lineages A and B" discussion, second-hand — this is Pekar et al.'s own restatement, within their paper, of a finding reported in Worobey et al. 2022; the intermediary is Pekar et al. itself). Pekar et al. also note a subsequently reported positive environmental sample, attributed by them to "Gao et al.," confirming lineage A's presence at the market via a discarded glove ([Pekar et al. 2022](../sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md), same subsection, second-hand — Pekar et al. relaying a finding attributed to a further party, "Gao et al.," not itself captured in this collection).

**Correlated-evidence flag.** Worobey et al. 2022 and Pekar et al. 2022 are companion papers published together (Science, same issue), share eighteen authors including Michael Worobey, Jonathan Pekar, Alexander Crits-Christoph, Edward Holmes, Andrew Rambaut, Robert Garry, and Kristian Andersen, and explicitly cross-reference each other's findings in their own text. Pekar et al.'s corroborating claim about lineage-A cases is not an independent replication by a separate team — it is the same author group's molecular paper citing its own epidemiological companion paper. Readers should not treat "two papers agree" here as two independent lines of evidence without accounting for this authorship overlap — the same independence caveat the root note raises for the zoonotic-track literature generally.

## The contested reading: what the sources themselves hedge

No captured source makes an explicit, named case that the market was merely an amplifier rather than the origin point. What the captured sources provide instead are hedges and open questions, from the market-epicenter argument's own proponents and from the one official assessment that addresses the question directly:

**The WHO-China joint study 2021's own non-conclusion.** The report, working from an earlier and smaller version of the same case dataset Worobey et al. later reanalyzed, explicitly declines to attribute the non-market cases to the market:

> "Transmission within the wider community in December could account for cases not associated with the Huanan Market... No firm conclusion therefore about the role of the Huanan Market can be drawn."

([WHO-China joint study 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md), report's own caveats and limitations, verbatim.) This is a direct, sourced alternative reading of the same underlying pattern Worobey et al. later analyze: cases without a market link could reflect either market-centered zoonotic spread reaching into the surrounding community (Worobey et al.'s reading) or ordinary community transmission that happens not to be market-centered at all (the WHO-China report's stated alternative, offered without adjudicating between the two).

**The ascertainment-bias question is raised and argued against by Worobey et al. itself, not asserted by a named opposing party.** As described above, Worobey et al. construct and rebut the objection that market-centered clustering reflects where contact-tracing looked, using the workplace-versus-residence distinction. No captured source stakes out the opposing position — that the market-centered pattern *is* best explained by ascertainment bias or by the market having served as an amplifying, high-contact venue rather than a true zoonotic point source — as its own asserted conclusion. Per this collection's contract, that reading is recorded here as an open question the sources themselves acknowledge and partially engage (Worobey et al.'s own limitations discussion; the WHO-China report's non-conclusion), not attributed to an unnamed party. Whether a named source pressing the amplifier reading exists in the wider literature is a capture gap (see below), not a settled absence.

## What depends on what

- Worobey et al.'s spatial-epicenter claim depends on the accuracy and completeness of the underlying case-location dataset, most of which originates from the WHO-China joint study's own 174-case set (the same dataset the WHO-China report itself says needed "a full joint review" it did not have time to complete).
- Pekar et al.'s corroborating molecular claim for lineage A depends on Worobey et al.'s spatial analysis, and both depend on the Chinese-CDC-collected environmental-sample dataset from the market — the same underlying sample collection cited in the Worobey abstract's live-mammal-vendor finding and in Pekar et al.'s reference to "Gao et al."'s reported glove sample. A single upstream dataset, collected and controlled by Chinese CDC, sits underneath multiple analyses that read as separate lines of support.
- The market-origin reading and the "no firm conclusion" / community-transmission reading are not adjudicated against each other by any captured source; both are compatible with the same spatial-clustering data, and no captured source presents new data that would discriminate between them.
- Whether ascertainment bias fully explains the market-centered pattern is answerable only if the residence-versus-workplace distinction Worobey et al. lean on turns out not to itself be a proxy for something ascertainment-related (e.g. residence near the market correlating with the same social/occupational networks that produced market linkage in the first place) — a question the captured sources do not settle.

## Gaps in this map

- **No named source arguing the market was an amplifier, not the origin, is captured.** The general ascertainment-bias concern is present in the sources only as a hypothesis Worobey et al. raise and argue against themselves — the map cannot attribute the opposing verdict to a specific holder without such a source.
- **The raccoon-dog metagenomic reanalyses (Crits-Christoph, Débarre, et al. 2023) of the market environmental samples are not captured.** These reanalyses of the same Chinese-CDC sample dataset are widely reported to bear directly on this contested joint (whether the positive environmental samples reflect specific susceptible-species presence) and their absence is a significant capture gap, already flagged at the case level in the root note's gaps section.
- **The correlated-evidence problem is flagged, not resolved.** This note records the Worobey/Pekar authorship overlap and shared-dataset dependency; it does not (and, per this collection's contract, should not) attempt to weight how much independent corroborating value Pekar et al.'s lineage-A finding adds once that overlap is accounted for.
- **The corrections issued to both papers are not assessed here.** Both source snapshots note their respective papers received a correction/erratum after publication; neither correction's content was captured or read, so this note cannot say whether either correction bears on the market-epicenter claim specifically.
- **The WHO-China report's own case-location data has not been independently checked against Worobey et al.'s reanalysis.** Both ultimately draw on overlapping case sets; whether Worobey et al.'s reanalysis diverges from or merely extends the WHO-China data underlying the original "no firm conclusion" finding is not addressed in either captured source.

---

Sources:

- [Worobey et al. 2022](../sources/worobey-2022-huanan-market-early-epicenter-covid19.md) — evidence: the market-epicenter spatial argument, its anti-ascertainment-bias reasoning, and its own no-animal-sample limitation
- [Pekar et al. 2022](../sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md) — evidence: the lineage-A geographic-proximity corroboration and its second-hand relay of Worobey's and "Gao et al."'s findings
- [WHO-China joint study 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md) — evidence: the report's own "no firm conclusion... about the role of the Huanan Market" caveat and its community-transmission alternative

Relevant Notes:

- [Whether SARS-CoV-2 arose from zoonotic spillover or a laboratory-associated incident](./whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md) — root: this note details the epidemiological track's market-epicenter joint, referenced there as "the market-epicenter joint has its own companion note"
- [Whether the furin cleavage site and RBD are evidence of laboratory manipulation](./furin-cleavage-site-and-genomic-features-contested-joint.md) — the genomic track's contested joint, the root note's other sharpest disagreement
- the official-assessments companion note (not yet written) — maps how WHO-China, ODNI, and SAGO each treat the market/lab question institutionally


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
=== PAIR REVIEW START: kb/covid/notes/huanan-market-epicenter-contested-joint.md :: kb/covid/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/covid/notes/huanan-market-epicenter-contested-joint.md :: kb/covid/notes/COLLECTION.md ===
