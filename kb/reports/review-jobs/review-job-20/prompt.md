Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-20/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/eggs/notes/diabetic-subgroup-as-a-contested-joint.md :: kb/eggs/notes/COLLECTION.md (review job id: 20)

Pre-resolved markdown links by target note:

### kb/eggs/notes/diabetic-subgroup-as-a-contested-joint.md

Resolved markdown links:
- [Rong 2013](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md) -> kb/eggs/sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md
- [Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md) -> kb/eggs/sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md
- [Rong et al. 2013 (BMJ)](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md) -> kb/eggs/sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md
- [Drouin-Chartier et al. 2020 (BMJ)](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md) -> kb/eggs/sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md
- [Zhong et al. 2019 (JAMA)](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md) -> kb/eggs/sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md
- [Whether dietary cholesterol and egg consumption raise cardiovascular risk](./whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md) -> kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md

Target note contents (authoritative for this job):
=== note: kb/eggs/notes/diabetic-subgroup-as-a-contested-joint.md ===
---
description: Maps the diabetic subgroup in the egg/cholesterol case — the one place where the null-overall meta-analyses report an elevated CVD signal, of differing and contested strength
type: kb/types/note.md
tags: [eggs-case, subgroup, contested-joint]
---

# The diabetic subgroup as a contested joint in the egg/cholesterol evidence

Within the egg/cholesterol case, the diabetic subgroup is a distinct sub-question worth mapping on its own: it is the one place where the meta-analyses that report no overall egg–CVD association nonetheless report an *elevated* risk among people with diabetes. This note maps what each source says about that subgroup and how strongly, without resolving whether the signal is real. It is a joint where the "no association" position is internally non-uniform — a fact the null-side papers state themselves.

## The elevated signals, by source and strength

**Rong et al. 2013 (BMJ) — nominally significant:** in a subgroup of diabetic populations, "the relative risk of coronary heart disease comparing the highest with the lowest egg consumption was 1.54 (1.14 to 2.09; P=0.01)" ([Rong 2013](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md), Results, verbatim). This sits inside a paper whose overall conclusion is no association (CHD RR 0.99 per egg/day), so the paper reports a null main effect and a positive diabetic subgroup simultaneously.

**Drouin-Chartier et al. 2020 (BMJ) — weaker, boundary-straddling:** restricting its updated meta-analysis to people with type 2 diabetes, "the pooled relative risk for each egg per day increase was 1.25 (95% confidence interval 0.99 to 1.59) and the pooled relative risk for high versus low intake was 1.40 (1.00 to 1.97)" ([Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md), Results, verbatim). Both intervals touch or cross the null (1.25 is not significant at the 0.05 level; 1.40's lower bound sits at 1.00), so the 2020 signal is weaker and more equivocal than Rong's 2013 estimate — a difference visible on the numbers themselves, not an interpretation added here.

**Zhong et al. 2019 (JAMA):** the captured material does not report a separate diabetic-subgroup estimate; Zhong's positive association is a whole-population finding, and this snapshot does not establish how it broke down by diabetic status (see gaps). Its relevance to this joint is therefore unmapped rather than aligned.

## How the null-side papers themselves frame it

Both meta-analyses attach explicit caution to their own subgroup findings rather than leaning on them:

- Rong 2013: "These subgroup results should be interpreted with caution, because only a few studies focused on diabetic participants and particular stroke subtypes" ([Rong 2013](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md), Discussion, verbatim). The paper's "what this study adds" box still records the diabetic-CHD elevation as a finding worth flagging.
- Drouin-Chartier 2020 reports "evidence of considerable heterogeneity existed between studies" in the diabetic subgroup ([Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md), Results, verbatim).

Rong 2013 also offers, in its own voice, a candidate mechanism for why diabetics specifically might differ (apolipoprotein E/C-III dysregulation and insulin resistance affecting cholesterol transport) — recorded here as the paper's proposed explanation, per its Discussion (paraphrase layer), not as an established causal account.

## Why this joint matters to the wider map

- It qualifies the "eggs are fine" reading of the null meta-analyses: the same papers most cited for no overall association carry an attributed exception for a large clinical population.
- The two null-side estimates disagree in strength (Rong significant, Drouin-Chartier boundary-straddling), so even the exception is contested rather than settled.
- Because guideline documents (see the case root) speak to the general population, this subgroup is a place where the population-level map and the diabetic-specific evidence can come apart — relevant to how a reader should carry the general guidance to a diabetic individual, a step this collection maps but does not take.

## Gaps in this map

- Zhong 2019's breakdown by diabetic status (if any) is not captured, so the positive-finding paper's stance on this specific joint is unknown here.
- The individual diabetic-cohort studies pooled by Rong and Drouin-Chartier are not captured; the subgroup estimates enter only through the two meta-analyses' pooling.
- Whether any guideline body (DGAC, AHA) issued diabetic-specific cholesterol/egg guidance is not captured — the institutional sources in this case address the general population.
- The mechanistic claim (apoE/C-III, insulin resistance) is grounded only in Rong's Discussion paraphrase; no mechanism-focused source is captured to corroborate or contest it.

---

Sources:

- [Rong et al. 2013 (BMJ)](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md) — evidence: the nominally significant diabetic-CHD subgroup estimate and its stated caution
- [Drouin-Chartier et al. 2020 (BMJ)](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md) — evidence: the weaker, boundary-straddling diabetic subgroup estimate and its heterogeneity note
- [Zhong et al. 2019 (JAMA)](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md) — evidence: the whole-population positive finding whose diabetic breakdown is not captured

Relevant Notes:

- [Whether dietary cholesterol and egg consumption raise cardiovascular risk](./whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md) — the case root; this note expands its "contested joint" section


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
=== PAIR REVIEW START: kb/eggs/notes/diabetic-subgroup-as-a-contested-joint.md :: kb/eggs/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/eggs/notes/diabetic-subgroup-as-a-contested-joint.md :: kb/eggs/notes/COLLECTION.md ===
