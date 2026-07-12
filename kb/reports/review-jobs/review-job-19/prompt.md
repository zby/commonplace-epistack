Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-19/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/eggs/notes/2015-dietary-guideline-cholesterol-reversal-and-its-limits.md :: kb/eggs/notes/COLLECTION.md (review job id: 19)

Pre-resolved markdown links by target note:

### kb/eggs/notes/2015-dietary-guideline-cholesterol-reversal-and-its-limits.md

Resolved markdown links:
- [DGAC 2015 report](../sources/dgac-2015-scientific-report.md) -> kb/eggs/sources/dgac-2015-scientific-report.md
- [DGA 2015-2020 final policy](../sources/dietary-guidelines-for-americans-2015-2020.md) -> kb/eggs/sources/dietary-guidelines-for-americans-2015-2020.md
- [AHA 2019 advisory](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md) -> kb/eggs/sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md
- [DGAC 2015 Scientific Report](../sources/dgac-2015-scientific-report.md) -> kb/eggs/sources/dgac-2015-scientific-report.md
- [2015-2020 Dietary Guidelines for Americans (final policy)](../sources/dietary-guidelines-for-americans-2015-2020.md) -> kb/eggs/sources/dietary-guidelines-for-americans-2015-2020.md
- [AHA 2019 science advisory (Carson et al.)](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md) -> kb/eggs/sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md
- [Whether dietary cholesterol and egg consumption raise cardiovascular risk](whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md) -> kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md

Target note contents (authoritative for this job):
=== note: kb/eggs/notes/2015-dietary-guideline-cholesterol-reversal-and-its-limits.md ===
---
description: How far the 2015 DGAC, the final 2015-2020 Dietary Guidelines, and the AHA 2019 advisory each went in dropping the 300 mg/day cholesterol cap — three distinct positions, not one reversal
type: kb/types/note.md
tags: [eggs-case, position-map, guidelines]
---

# The 2015 dropping of the dietary-cholesterol limit and how far each body went

The 300 mg/day dietary-cholesterol cap, present in U.S. Dietary Guidelines through the 2010 edition, was dropped in 2015. This is often shorthanded as a single event — "the guidelines dropped the cholesterol limit" — but the sourced record shows three distinct institutional voices that do not say the same thing: the 2015 Dietary Guidelines Advisory Committee's (DGAC) evidence report, the final 2015-2020 Dietary Guidelines for Americans policy document that the DGAC's report fed into, and the American Heart Association's (AHA) 2019 science advisory that followed. This note maps how far each one went, keeping the three positions distinct rather than treating the second as a restatement of the first or the third as a restatement of either. No position here is asserted in this collection's own voice, and this note does not judge which body's caution level is correct.

## The 2015 DGAC's evidence-chapter conclusion: "not a nutrient of concern"

The 2015 DGAC's Scientific Report — the advisory committee's evidence review, submitted to the Secretaries of HHS and Agriculture ahead of the final policy document — states, answering its own Part D Chapter 1 Question 2 ("Of the nutrients that are underconsumed or overconsumed... which present a substantial public health concern?"):

> "Previously, the Dietary Guidelines for Americans recommended that cholesterol intake be limited to no more than 300 milligrams per day. The 2015 DGAC will not bring forward this recommendation because available evidence shows no appreciable relationship between consumption of dietary cholesterol and serum cholesterol, consistent with the conclusions of the AHA/ACC report. **Cholesterol is not a nutrient of concern for overconsumption.**"

([DGAC 2015 report](../sources/dgac-2015-scientific-report.md), Part D Ch.1 Q2, verbatim.)

This is the most categorical of the three positions: no numeric limit, and no qualitative caution attached — cholesterol is affirmatively removed from the "nutrients of concern" list, on the stated ground that dietary cholesterol has no appreciable relationship to serum cholesterol.

**Where this conclusion sits matters to how it should be weighted.** It appears only inside the report's Part D evidence-review chapters (the "Science Base," pp. 47-371), not in Part A, the Executive Summary (pp. 1-7). The snapshot's ingest checked the Executive Summary's text directly for this passage: "no 'cholesterol' or 'nutrient of concern' hits in the Executive Summary section of this capture's extracted text," and the Executive Summary's discussion of overconsumed nutrients instead emphasizes sodium and saturated fat ([DGAC 2015 report](../sources/dgac-2015-scientific-report.md), "Where this sits in the report," paraphrase layer — the negative-search finding and the Executive Summary's emphasis are the capturing agent's own-words characterization of the extracted text, not a verbatim quotation). The DGAC's report is an advisory committee's input to policy, not policy itself — a distinction the next section turns on.

## The final 2015-2020 Dietary Guidelines: a partial adoption, not a full one

The DGAC's report is advisory; the binding federal policy is the separate 2015-2020 Dietary Guidelines for Americans document (8th edition, published December 2015) that HHS and USDA issued downstream of it. That document's own Chapter 1 headline "Key Recommendations" list — the quantitative-limits list the guidelines hold diet components to — omits dietary cholesterol entirely:

> "Key Recommendations that are quantitative are provided for several components of the diet that should be limited... Consume less than 10 percent of calories per day from added sugars / Consume less than 10 percent of calories per day from saturated fats / Consume less than 2,300 milligrams (mg) per day of sodium / If alcohol is consumed, it should be consumed in moderation..."

([DGA 2015-2020 final policy](../sources/dietary-guidelines-for-americans-2015-2020.md), Ch.1 Key Recommendations, verbatim.) No cholesterol line appears in that list — the 300 mg/day cap is gone from the guidelines' quantitative recommendation set, structurally paralleling the DGAC report's own Executive-Summary silence on cholesterol.

But the same chapter's dedicated "Dietary Cholesterol" subsection does **not** adopt the DGAC's "not a nutrient of concern" framing. It states instead:

> "The Key Recommendation from the 2010 Dietary Guidelines to limit consumption of dietary cholesterol to 300 mg per day is not included in the 2015 edition, but this change does not suggest that dietary cholesterol is no longer important to consider when building healthy eating patterns. As recommended by the IOM, individuals should eat as little dietary cholesterol as possible while consuming a healthy eating pattern."

And, a few sentences later, gives its own stated reason for not substituting a different number:

> "Adequate evidence is not available for a quantitative limit for dietary cholesterol specific to the Dietary Guidelines."

(Both [DGA 2015-2020 final policy](../sources/dietary-guidelines-for-americans-2015-2020.md), Ch.1 Dietary Cholesterol, verbatim.)

**This is a partial adoption, and the gap is the load-bearing fact for this note.** The final policy agrees with the DGAC on removing the numeric cap from its Key Recommendations, but explicitly declines the DGAC's "cholesterol is not a nutrient of concern for overconsumption" framing, replacing it with "eat as little dietary cholesterol as possible" — a retained qualitative caution the DGAC report (in the passage captured in this collection) does not carry. The final document also states its reason as an evidentiary gap for a *quantitative* limit specifically ("adequate evidence is not available for a quantitative limit"), not as agreement with the DGAC's stronger claim that dietary cholesterol and serum cholesterol show "no appreciable relationship." These are attributed to two different documents and must not be conflated: "the DGAC" said cholesterol is not a nutrient of concern; "the 2015-2020 Dietary Guidelines" (the final, binding policy, a distinct and downstream document) said only that it dropped the number while still urging minimization. A note or reader attributing the "not a nutrient of concern" framing to "the Dietary Guidelines" generically, without specifying DGAC-report vs. final-policy edition, misattributes the stronger claim to the more cautious document.

Eggs themselves are not singled out for caution in the final policy beyond this general cholesterol guidance: they remain listed as a recommended member of the "Meats, Poultry, Eggs" protein-foods subgroup and are named as the leading dietary source of choline among protein foods, with no egg-specific limiting statement distinct from the cholesterol passage above ([DGA 2015-2020 final policy](../sources/dietary-guidelines-for-americans-2015-2020.md), "Eggs specifically," paraphrase layer).

## The AHA 2019 advisory: a two-tier position, declining a number on different grounds

The AHA's 2019 science advisory (Carson et al., published in *Circulation*) was written, by its own account, in direct response to the guideline change: its opening sentence frames the advisory's reason for existing as addressing "questions about [dietary cholesterol's] role with respect to cardiovascular disease" that followed "the elimination of specific dietary cholesterol target recommendations in recent guidelines" ([AHA 2019 advisory](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md), abstract, verbatim). Its own position, from the same abstract, is a two-tier split between evidence types rather than a single verdict:

> "Evidence from observational studies conducted in several countries generally does not indicate a significant association with cardiovascular disease risk. Although meta-analyses of intervention studies differ in their findings, most associate intakes of cholesterol that exceed current average levels with elevated total or low-density lipoprotein cholesterol concentrations."

([AHA 2019 advisory](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md), abstract, verbatim.) That is: the observational (hard-outcome) tier generally shows no significant CVD association, while the intervention-study (biomarker) tier mostly does show an above-average-intake-to-elevated-LDL/total-cholesterol link. The advisory also declines to restore a numeric target, but its stated reason differs from the final policy's evidentiary-gap reason above — the AHA's is a practicality argument:

> "A recommendation that gives a specific dietary cholesterol target within the context of food-based advice is challenging for clinicians and consumers to implement; hence, guidance focused on dietary patterns is more likely to improve diet quality and to promote cardiovascular health."

It directs readers instead toward whole dietary patterns (Mediterranean-style, DASH-style) that are "inherently relatively low in cholesterol" ([AHA 2019 advisory](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md), abstract, verbatim, both passages).

**This is neither the DGAC's "not a nutrient of concern" framing nor a simple restatement of the final policy's "as little as possible" caution.** The AHA advisory gives the intervention/biomarker evidence more explicit weight than the DGAC passage captured in this collection does, but it also does not reject the final policy's pattern-based approach — it explicitly endorses pattern-based guidance as the preferable route, for a reason (clinical/consumer implementability) distinct from the final policy's stated reason (evidentiary insufficiency for a number). The snapshot itself flags that whether this amounts to a "walk-back toward caution" relative to the DGAC's framing is not something its abstract-only capture can settle with certainty, since the fuller argument (if any) engaging the DGAC or the 300 mg cap by name is in the paywalled full text, not captured here ([AHA 2019 advisory](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md), "own-words summary," paraphrase layer — this is the capturing agent's assessment of what the abstract can and cannot establish, not a claim of the advisory's own text).

**A second-hand, unverified claim worth flagging and not relying on:** the advisory is widely characterized as recommending "up to one egg a day" (two for older adults with healthy cholesterol) as practical guidance. That figure is not in the captured abstract. It reaches this collection only second-hand, via a 2023 heart.org news article (Michael Merschel, AHA News) that quotes the advisory as saying healthy people "can include up to a whole egg or the equivalent in their diets each day," with older people able to have two ([AHA 2019 advisory](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md), "Secondary corroboration (heart.org, 2023...)," second-hand — a news article's quote-of-a-quote, not independently verified against the advisory's primary text). This note records that the claim exists and is attributed to the advisory by a secondary source, but does not treat it as the advisory's own stated position until the primary text is captured.

## What depends on what

- The three positions differ on **two independent axes**: whether to state a categorical "not a nutrient of concern" conclusion (DGAC: yes; final policy: no; AHA: no, more cautiously than the DGAC but not restoring a number either), and whether to retain qualitative caution language (DGAC evidence-chapter passage as captured: no caution language; final policy: yes, "as little as possible"; AHA: no explicit "as little as possible" language in the captured abstract, but an accepted intervention-study LDL link that functions as its own form of caution).
- The final policy's gap from the DGAC report is not a contradiction so much as a narrower, more cautious selection from what the DGAC offered: the final policy took the "drop the number" half of the DGAC's conclusion but declined the "not a nutrient of concern" half, substituting its own "adequate evidence is not available for a quantitative limit" reasoning.
- The DGAC report's location — evidence chapters, not Executive Summary — and the final policy's parallel absence of cholesterol from its Executive Summary and Key Recommendations list are structurally similar facts (the claim doesn't reach either document's headline framing) but are drawn from two different documents and should not be cited as if they were the same finding.
- The AHA advisory's relationship to the two guideline documents is explicitly a response, not an independent starting position — its opening sentence frames itself as addressing the guidelines' cholesterol-target removal — which is itself a reason its position should be read against the guideline documents' text, not in isolation.
- This note maps the institutional/guideline arc specifically. The underlying epidemiological evidence the DGAC, the final policy, and the AHA each drew on or since responded to — including the Zhong 2019 positive dose-response finding and the Rong 2013 / Drouin-Chartier 2020 null meta-analyses — is mapped in the root note and (as of this writing) not yet split into its own sibling note; see `whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md`'s "epidemiological contestation" section for that layer, until a dedicated epidemiology-dispute note exists.

## Gaps in this map

- The pre-2015 Dietary Guidelines (the 300 mg/day cap stated in its own voice, not through a later document's retrospective summary) are not captured in this collection; the cap enters this map only through the DGAC report's and the final policy's own retrospective descriptions of it.
- The 2013 AHA/ACC lifestyle-management report, which the DGAC report cites as consistent with its own conclusion ("consistent with the conclusions of the AHA/ACC report"), is not captured directly — so that specific claimed consistency cannot be checked against the AHA/ACC report's own text.
- The AHA 2019 advisory is captured abstract-only; its full-text discussion (if any) of the DGAC report or the 300 mg cap by name, and its full argument for the intervention-study LDL/total-cholesterol conclusion, are not available in this collection.
- The AHA advisory's widely cited egg-count practical guidance (up to one egg/day, two for older adults) is second-hand via a 2023 news article and explicitly unverified against the advisory's primary text — treat it as reported, not established, until repaired.
- Whether the DGAC report's Part D Question 2 answer engages any dissent internal to the committee (a minority view, if one existed) is not addressed by this capture, which quotes only the majority conclusion as published.

---

Sources:

- [DGAC 2015 Scientific Report](../sources/dgac-2015-scientific-report.md) — evidence: the "not a nutrient of concern" reversal and its location in the evidence chapters, not the Executive Summary
- [2015-2020 Dietary Guidelines for Americans (final policy)](../sources/dietary-guidelines-for-americans-2015-2020.md) — evidence: the cap dropped from quantitative Key Recommendations, qualitative caution retained, and the document's own stated evidentiary reasoning
- [AHA 2019 science advisory (Carson et al.)](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md) — evidence: the two-tier observational-vs-intervention position and the declined numeric target; abstract-only capture, egg-count guidance second-hand and unverified

Relevant Notes:

- [Whether dietary cholesterol and egg consumption raise cardiovascular risk](whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md) — root position map; this note details the institutional/guideline arc that root note's "institutional positions" section summarizes, and points to its "epidemiological contestation" section for the underlying study evidence


Requested review criteria (authoritative for this job):
=== criterion: kb/eggs/notes/COLLECTION.md ===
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
# Writing conventions for kb/eggs/notes/ (dialectical/evidential contract)

## Text contract and neutrality goal

This collection is the casebook for the egg/cholesterol nutrition case: the contested relationship between dietary cholesterol (and egg consumption specifically) and cardiovascular disease risk — a smaller case than the other two, added from a ChatGPT-suggested candidate, where the disagreement runs through decades of shifting dietary-guideline positions, observational-study limitations, and industry-funding disclosures.

This collection uses Commonplace's dialectical/evidential text-contract profile. It is neither `kb/notes/`'s theoretical profile nor `kb/reference/`'s descriptive profile: those are first-person-committed collections whose quality bar is "is this claim true?" This collection's quality bar is **does this note faithfully represent the state of contestation, with every position sourced and attributed?** It is not "is this claim true?" and not "do I still believe this?" — it is a stance-neutral map of a live public disagreement, deliberately refusing to average the disagreement away or resolve it inside this collection.

In discourse terms this is *report* mode with **mandatory evidentiality**: every proposition here is an assertion about an assertion (who said what, on what basis), not a first-person argument. If a note starts asserting on its own authority — even implicitly, by omitting who holds a position — it has drifted out of this collection's contract.

Adjudicating whether dietary cholesterol actually raises cardiovascular risk is explicitly **out of scope for this collection**. If that ever happens for this case, it is a separate, clearly labeled downstream layer — not something folded into a casebook note.

## Title convention

**Topical titles, not claim titles.** Unlike `kb/notes/` (claim-as-title: "since [title] reads naturally as prose"), a title here names a sub-question or a position-holder's stance as a topic, not an assertion this collection itself is making. A casebook node must not assert.

- Good: "Whether dietary cholesterol intake raises serum LDL", "The 2015 Dietary Guidelines committee's reversal on cholesterol limits", "The egg-industry-funded-study objection"
- Avoid: "Eating eggs does not raise heart disease risk" — that phrasing asserts a verdict in the collection's own voice, even if it accurately summarizes one party's position. Attribute it instead: title the note by the topic, and attribute the verdict to its holder in the body.

## Attribution requirement (mandatory evidentiality)

Every proposition in this collection must carry, as structure, not prose color:

1. **An attributed asserter** — who holds this position (a named individual, institution, or paper — e.g. "the 2015-2020 Dietary Guidelines Advisory Committee", "a named cardiology researcher", "an industry-funded cohort study's authors"), kept separate from any judgment about whether the position is correct. Party/position attribution is what lets the map stay neutral: "asserted by [guideline committee]" and "asserted by [dissenting researcher]" sit side by side without either being the note's own voice.
2. **A source-span citation** — a pointer at the exact passage the proposition rests on, not just a link to the source file as a whole, so a reader (or a review pass) can verify the cited passage still says what the proposition claims it says.

On citation granularity — **adopt the convention proven on the black-hole case** (see `kb/notes/citation-granularity-is-capped-by-capture-fidelity.md` and the LHC notes contract). Every attributed proposition carries three parts:

1. **File-level link** to the snapshot in `../sources/`, plus
2. **A prose locator** — the section/heading (or the source's own section number, table, or figure) the proposition rests on, plus
3. **A grounding-layer marker** — *verbatim* (quote it, only when the snapshot carries it verbatim); *paraphrase layer* (grounded in the snapshot's own-words summary — say so, and do not use quotation marks; the authoritative text is the sibling artifact); or *second-hand* (the captured text is itself another party's restatement — name the intermediary).

Nutrition sources make the second-hand layer common and load-bearing: a guideline report characterizing the evidence base, a news article reporting a study's finding, a meta-analysis restating its included trials' results — each is a restatement whose fidelity is an assumption the citation must expose. Capture load-bearing passages into a snapshot's verbatim layer at ingest time; citation granularity downstream is capped by capture fidelity, not link syntax.

## Review

For collection-conformance review, treat the following as the operative test. Structural checks owned by the note type or deterministic validator are out of scope.

- The title is topical or explicitly names a position holder; it does not state a verdict in the collection's own voice.
- Every substantive proposition names the person, institution, document, or party asserting it. Synthesis, dependency, and gap sections receive the same scrutiny as position summaries. **Proximity to a citation does not confer attribution.** A sentence that characterizes an argument's strength, sufficiency, or fate — "narrows but does not close," "answers the objection," "conceded the point," "rather than settled in their favor" — is the collection's own voice whenever those words are the note's rather than the cited passage's, however well-cited the neighbouring sentence is. Do not accept the charitable reading that such a gloss merely "restates" or "is grounded in" the adjacent source: ask whether the cited passage itself performs that evaluation. If it does not, the bullet is unmet. An unavoidable analytical observation must be explicitly labelled as the note's own.
- Every evidential citation points to a file under this case's `sources/` and carries a prose locator plus an accurate grounding-layer marker (`verbatim`, `paraphrase layer`, or `second-hand`). A casebook note, root note, or workshop artifact may orient navigation but may not enter the evidence chain as a source.
- Competing positions are represented with comparable interpretive care. Do not demand equal word counts, and do not settle for counting headings — one heading per side can still be asymmetric. **Judge by evidential grade:** weaker-grade material (a press-reported rebuttal, a second-hand restatement, an institutional press quote) placed *inside* a position's own section borrows that section's authority and inflates the side it favours; grade-mixed material belongs in its own marked section. Also flag loaded evaluative vocabulary, an objection paraphrased more weakly than its source, and a favored position presented as the unmarked frame.
- The note preserves uncertainty, study-dependence, and provenance boundaries. It does not silently upgrade a paraphrase to a quotation, a second-hand report to a primary assertion, overlapping cohorts or methods to independent evidence, or an attributed confidence judgment to the collection's own confidence.

## Maintenance semantics

The maintenance question for a note here is **"is this still an accurate map of the debate?"** — not "do I still believe this?" A note goes stale when:

- the attribution stops matching what the party actually asserts (guideline committees in particular have revised their own past positions — a note attributing a stance to "the Dietary Guidelines" needs to track which edition it means), or
- a new sourced position emerges that the current map doesn't represent.

A note does *not* go stale because a maintainer's personal view of cholesterol's health effects changed, or because current guidelines have shifted toward one side. A guideline revision is itself a new sourced position to add to the map, not grounds to silently overwrite the older attributed position it revised.

## Link grammar (provisional — first cut, expected to change)

This section is deliberately unfinished. A polished dialectical/argument-mapping link vocabulary (`supports`, `rebuts`, `undercuts`, `is-evidence-for`, `depends-on`, `correlated-with`/`independent-of` in the Toulmin/IBIS tradition) is a candidate worth watching here too — nutrition epidemiology in particular has a well-known correlated-evidence problem (many observational studies share cohorts, funding sources, or methodology), where an `independent-of`/`correlated-with` distinction could matter for how much weight a cluster of studies should carry — but it is **not decided**. Do not invent or adopt a full label ontology before the first worked case has actually needed it; grow the vocabulary from demonstrated need, the same way Commonplace's own collections do (collection-owned link semantics).

Until then:

- Use Commonplace's ordinary link mechanics (inline for strongest commitment with a connective word, footer for labelled links: `- [title](path) — label: context phrase`).
- Prefer plain, self-explanatory labels over inventing new ones (e.g. `see-also`, or a plain-language footer phrase describing the relationship) until a real recurring need justifies a typed label.
- If this case's first worked notes reveal that a `depends-on` or `contradicts`-style edge is genuinely load-bearing, propose it locally here first, use it, and log it to `backlog-to-commonplace.md` as a type/instruction gap once it has proven itself — don't presuppose the vocabulary now.

## Types

Plain `note` type only (`kb/types/note.md`). No new type or schema is introduced by this contract — the dialectical/evidential requirements above (attribution, source-span citation, topical titling) are conventions enforced by this `COLLECTION.md`, not by frontmatter schema, until a worked case demonstrates a need for more structure.

## Outbound links

Scan `../sources/` (this case's captured material) for citation targets, and the global `kb/notes/` for transferable methodology this casework might already rely on. Case namespaces are isolated — do not link into `kb/lhc/` or `kb/covid/`. Do not link into `kb/work/` or `kb/instructions/`.

## What does NOT belong here

- Captured source material → `../sources/`
- A verdict on whether dietary cholesterol actually raises cardiovascular risk → out of scope for this collection entirely; a separate, labeled downstream layer if it ever exists
- Material for the black-hole or lab-leak cases → their own case namespace
- Transferable claims about KB methodology this casework surfaces → global `kb/notes/` (and log the need in `backlog-to-commonplace.md` if it's framework-relevant)


Output template:
=== PAIR REVIEW START: kb/eggs/notes/2015-dietary-guideline-cholesterol-reversal-and-its-limits.md :: kb/eggs/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/eggs/notes/2015-dietary-guideline-cholesterol-reversal-and-its-limits.md :: kb/eggs/notes/COLLECTION.md ===
