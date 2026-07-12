Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-22/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/eggs/notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md :: kb/eggs/notes/COLLECTION.md (review job id: 22)

Pre-resolved markdown links by target note:

### kb/eggs/notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md

Resolved markdown links:
- [Zhong 2019](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md) -> kb/eggs/sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md
- [Rong 2013](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md) -> kb/eggs/sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md
- [Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md) -> kb/eggs/sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md
- [The diabetic subgroup as a contested joint](diabetic-subgroup-as-a-contested-joint.md) -> kb/eggs/notes/diabetic-subgroup-as-a-contested-joint.md
- [Zhong et al. 2019 (JAMA)](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md) -> kb/eggs/sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md
- [Rong et al. 2013 (BMJ)](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md) -> kb/eggs/sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md
- [Drouin-Chartier et al. 2020 (BMJ)](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md) -> kb/eggs/sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md
- [Whether dietary cholesterol and egg consumption raise cardiovascular risk](whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md) -> kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md

Target note contents (authoritative for this job):
=== note: kb/eggs/notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md ===
---
description: Maps Zhong 2019's positive dietary-cholesterol/egg-CVD dose-response finding versus the null results in the Rong 2013 and Drouin-Chartier 2020 BMJ meta-analyses, including the direct rebuttal
type: kb/types/note.md
tags: [eggs-case, position-map, epidemiology]
---

# The Zhong-2019 positive finding versus the null-association meta-analyses

This note zooms into the hard-clinical-outcome tier of the egg/cholesterol case (see the root note's "epidemiological contestation" section): three cohort-evidence sources — Zhong et al. 2019 (JAMA), Rong et al. 2013 (BMJ), and Drouin-Chartier et al. 2020 (BMJ) — disagree on whether dietary cholesterol or egg intake is associated with incident cardiovascular disease (CVD), and one of the null-finding papers directly names and rebuts the positive one. All three studies self-describe as observational: Zhong pools individual-participant data from prospective cohorts; Rong's own Design field states "Dose-response meta-analysis of prospective cohort studies" (verbatim); Drouin-Chartier's own Design field states "Prospective cohort study, and a systematic review and meta-analysis of prospective cohort studies" (verbatim) — none is a randomized controlled trial on hard clinical outcomes. This note maps the disagreement; it does not resolve it.

## Zhong et al. 2019's positive dose-response finding

**The headline finding:** pooling individual-participant data from 6 US prospective cohorts (29,615 participants, median follow-up 17.5 years), the paper reports, verbatim from its abstract: "Each additional 300 mg of dietary cholesterol consumed per day was significantly associated with higher risk of incident CVD (adjusted HR, 1.17 [95% CI, 1.09-1.26]; adjusted ARD, 3.24% [95% CI, 1.39%-5.08%]) and all-cause mortality (adjusted HR, 1.18 [95% CI, 1.10-1.26]; adjusted ARD, 4.43% [95% CI, 2.51%-6.36%]). Each additional half an egg consumed per day was significantly associated with higher risk of incident CVD (adjusted HR, 1.06 [95% CI, 1.03-1.10]; adjusted ARD, 1.11% [95% CI, 0.32%-1.89%]) and all-cause mortality (adjusted HR, 1.08 [95% CI, 1.04-1.11]; adjusted ARD, 1.93% [95% CI, 1.10%-2.76%])." ([Zhong 2019](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md), Abstract, verbatim).

**The secondary finding — egg association attenuates to null after adjusting for cholesterol:** the same abstract states, verbatim, that the egg-consumption associations with incident CVD (adjusted HR 0.99 [0.93-1.05]) and all-cause mortality (adjusted HR 1.03 [0.97-1.09]) "were no longer significant after adjusting for dietary cholesterol consumption" ([Zhong 2019](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md), Abstract, verbatim). The authors' own interpretation of this attenuation — that it identifies cholesterol specifically, and not some other egg component, as the operative pathway linking egg consumption to CVD risk — is captured only in the snapshot's own-words summary of the paper's Results and Discussion, not as a verbatim quote (paraphrase layer: [Zhong 2019](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md), Results and Discussion sections).

**Stated policy relevance:** the paper's closing Conclusions state, verbatim: "Among US adults, higher consumption of dietary cholesterol or eggs was significantly associated with higher risk of incident CVD and all-cause mortality in a dose-response manner. These results should be considered in the development of dietary guidelines and updates." ([Zhong 2019](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md), Conclusions, verbatim).

## The null-overall findings — Rong 2013 and Drouin-Chartier 2020

**Rong et al. 2013:** a dose-response meta-analysis of 8 articles/17 reports of prospective cohort studies reports, verbatim from its abstract: "The summary relative risk of coronary heart disease for an increase of one egg consumed per day was 0.99 (95% confidence interval 0.85 to 1.15; P=0.88 for linear trend) without heterogeneity among studies (P=0.97, I2=0%). For stroke, the combined relative risk for an increase of one egg consumed per day was 0.91 (0.81 to 1.02; P=0.10 for linear trend) without heterogeneity among studies (P=0.46, I2=0%)." Its stated Conclusions: "Higher consumption of eggs (up to one egg per day) is not associated with increased risk of coronary heart disease or stroke." ([Rong 2013](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md), Abstract, verbatim).

**Drouin-Chartier et al. 2020:** three large US cohorts (NHS, NHS II, HPFS) plus an updated meta-analysis report, verbatim from the abstract: for the pooled cohort analysis, "consumption of at least one egg per day was not associated with incident cardiovascular disease risk after adjustment for updated lifestyle and dietary factors associated with egg intake (hazard ratio for at least one egg per day v less than one egg per month 0.93, 95% confidence interval 0.82 to 1.05)"; for the updated meta-analysis (33 risk estimates, 1,720,108 participants), "an increase of one egg per day was not associated with cardiovascular disease risk (pooled relative risk 0.98, 95% confidence interval 0.93 to 1.03, I2=62.3%)." Its stated Conclusions: "moderate egg consumption (up to one egg per day) is not associated with cardiovascular disease risk overall, and is associated with potentially lower cardiovascular disease risk in Asian populations." ([Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md), Abstract, verbatim).

## The direct rebuttal edge

Drouin-Chartier's Discussion names Zhong's study directly and offers a methodological explanation for its divergent result. Verbatim: "...a recent study conducted in the Lifetime Risk Pooling Project, which comprises 30 000 people from six prospective US cohorts followed for 17.5 years, reported a positive association between egg consumption and cardiovascular disease risk; this finding reignited the debate on eggs, dietary cholesterol, and cardiovascular health. In that study, each additional 0.5 egg per day increase was associated with a higher risk of coronary heart disease (hazard ratio 1.07, 95% confidence interval 1.01 to 1.12) and stroke (1.10, 1.03 to 1.18). The observed positive associations at such low intakes could be attributable to the lack of simultaneous control for dietary confounders (such as red meat) and body mass index, which could have led to an overestimate of the association." ([Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md), Discussion, verbatim).

This is Drouin-Chartier's own attributed characterization of Zhong's study, not this note's assessment, and not an independently verified finding — Zhong's paper is not on record in its own snapshot as agreeing with this explanation for its result.

## Where the dispute turns

**Confounding control.** Drouin-Chartier's rebuttal names two specific unadjusted-for confounders: red meat intake and body mass index (BMI). Drouin-Chartier's own abstract supports the relevance of at least one of these in its own cohorts: "Participants with a higher egg intake had a higher body mass index, were less likely to be treated with statins, and consumed more red meats" ([Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md), Abstract, verbatim) — i.e., in Drouin-Chartier's own data, egg intake correlates with both candidate confounders, which is the descriptive basis for suspecting they could distort an unadjusted or under-adjusted estimate. Drouin-Chartier states its own fully-adjusted model "accounted for updated lifestyle and dietary characteristics associated with egg intake" (verbatim, [Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md), Key findings/Results). Zhong's own abstract states its model adjusted for "demographic, socioeconomic, and behavioral factors" (verbatim, [Zhong 2019](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md), Abstract) — a differently-worded adjustment set that does not itself name red meat or BMI. Whether Zhong's underlying model in fact controlled for red meat intake and BMI as covariates, separately from collecting them, is not settled by this map (see Gaps).

**Sample and follow-up differences.** The three sources draw on non-identical, non-overlapping cohort sets and time windows. Zhong pools 6 named US cohorts (ARIC, CARDIA, FHS, FOS, JHS, MESA), 29,615 participants, with cohort baseline years ranging from 1985 (CARDIA) to 2005 (JHS) and a median follow-up of 17.5 years (paraphrase layer, cohort names and baseline-year range: [Zhong 2019](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md), Methods; follow-up figure verbatim in Abstract). Drouin-Chartier's cohort analysis draws on three different named US cohorts (Nurses' Health Study 1980-2012, NHS II 1991-2013, Health Professionals' Follow-Up Study 1986-2012), 215,618 participants combined, with up to 32 years of follow-up and repeated diet measurement over that period (verbatim Setting line and follow-up figure, [Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md), Abstract; repeated-measurement design point, paraphrase layer, Introduction). Rong 2013 is an earlier meta-analysis (search cutoff June 2012) pooling 8 published studies — 3 Asian and 5 US cohorts — and by publication date could not have included either Zhong 2019 or Drouin-Chartier's own three-cohort analysis (paraphrase layer, study-characteristics description: [Rong 2013](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md), Section structure/Results). None of the three sources' primary cohort sets overlaps with either of the other two's.

**Shared observational design.** All three sources are cohort-based (individual pooled cohorts, or meta-analyses of cohort studies), not randomized trials measuring hard CVD outcomes — a design feature each paper discloses in its own abstract's Design field (see the framing paragraph above). None of the sources in this dispute can, by design, rule out residual confounding as an explanation for either the positive or the null result; Zhong's own stated limitations include that "residual confounding remains likely despite covariate adjustment" (paraphrase layer, summarizing the paper's own stated limitations: [Zhong 2019](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md), Limitations).

## What depends on what

- Drouin-Chartier's rebuttal of Zhong attaches specifically at the confounding-adjustment joint — whether red meat and BMI were adequately controlled in Zhong's model — not at sample size, study duration, or outcome ascertainment, which the rebuttal does not challenge.
- Whether that joint actually explains the divergence is unresolved in this map: it would require comparing the two papers' full covariate-adjusted models directly (not just their abstract-level adjustment descriptions), which this collection has not captured at that level of detail (see Gaps).
- The diabetic subgroup — a separate joint where the null-overall meta-analyses themselves report a positive signal — is mapped in its own sibling note, [The diabetic subgroup as a contested joint](diabetic-subgroup-as-a-contested-joint.md), and is not repeated here.
- Because all three sources share observational cohort design, resolving this dispute (if it is ever resolved) would need either full model-specification transparency across the disputed papers or a different evidentiary design — not simply another cohort study of the same kind. This is a structural observation about the shape of the evidence, not a claim about which side's estimate is closer to the truth.

## Gaps in this map

- Whether Zhong 2019's reported headline hazard ratios statistically adjusted for red meat intake and BMI specifically — as opposed to collecting them as covariates without including them in the reported model — is not established from this collection's abstract/own-words-level capture of Zhong; the paper's full Methods and Table 2 covariate list (not captured here) would be needed to check Drouin-Chartier's critique against Zhong's actual model specification.
- The two commentaries JAMA published alongside Zhong 2019 (an accompanying editorial and a "Reconsidering the Importance..." commentary, both flagged but not captured in the Zhong snapshot) are not captured here, so any published reply from Zhong's side — or a third party — to Drouin-Chartier's confounding critique is unmapped.
- Whether Drouin-Chartier's own updated meta-analysis (33 risk estimates) includes or excludes the Zhong 2019 estimate itself is not established from this snapshot's capture.
- This note does not re-map the diabetic subgroup or the funding/advocacy layer — see the root note and the diabetic-subgroup sibling note for those.

---

Sources:

- [Zhong et al. 2019 (JAMA)](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md) — evidence: the positive dose-response finding, its cholesterol-attenuation secondary finding, and its stated policy relevance
- [Rong et al. 2013 (BMJ)](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md) — evidence: the earlier null-overall meta-analysis, predating both other sources
- [Drouin-Chartier et al. 2020 (BMJ)](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md) — evidence: the null-overall cohort-plus-meta-analysis finding and the direct rebuttal of Zhong

Relevant Notes:

- [Whether dietary cholesterol and egg consumption raise cardiovascular risk](whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md) — root position map this note zooms in from
- [The diabetic subgroup as a contested joint](diabetic-subgroup-as-a-contested-joint.md) — sibling note mapping the one place the null-overall position is internally non-uniform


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
=== PAIR REVIEW START: kb/eggs/notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md :: kb/eggs/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/eggs/notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md :: kb/eggs/notes/COLLECTION.md ===
