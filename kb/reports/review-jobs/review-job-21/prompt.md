Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-21/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md :: kb/eggs/notes/COLLECTION.md (review job id: 21)

Pre-resolved markdown links by target note:

### kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md

Resolved markdown links:
- [DGAC 2015 report](../sources/dgac-2015-scientific-report.md) -> kb/eggs/sources/dgac-2015-scientific-report.md
- [DGA 2015-2020 final policy](../sources/dietary-guidelines-for-americans-2015-2020.md) -> kb/eggs/sources/dietary-guidelines-for-americans-2015-2020.md
- [AHA 2019 advisory](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md) -> kb/eggs/sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md
- [Zhong 2019](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md) -> kb/eggs/sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md
- [Rong 2013](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md) -> kb/eggs/sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md
- [Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md) -> kb/eggs/sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md
- [Barnard 2019](../sources/barnard-2019-industry-funding-cholesterol-research.md) -> kb/eggs/sources/barnard-2019-industry-funding-cholesterol-research.md
- [DGAC 2015 Scientific Report](../sources/dgac-2015-scientific-report.md) -> kb/eggs/sources/dgac-2015-scientific-report.md
- [2015-2020 Dietary Guidelines for Americans (final policy)](../sources/dietary-guidelines-for-americans-2015-2020.md) -> kb/eggs/sources/dietary-guidelines-for-americans-2015-2020.md
- [AHA 2019 science advisory (Carson et al.)](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md) -> kb/eggs/sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md
- [Zhong et al. 2019 (JAMA)](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md) -> kb/eggs/sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md
- [Rong et al. 2013 (BMJ)](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md) -> kb/eggs/sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md
- [Drouin-Chartier et al. 2020 (BMJ)](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md) -> kb/eggs/sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md
- [Barnard et al. 2019](../sources/barnard-2019-industry-funding-cholesterol-research.md) -> kb/eggs/sources/barnard-2019-industry-funding-cholesterol-research.md

Target note contents (authoritative for this job):
=== note: kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md ===
---
description: Root position map for the egg/dietary-cholesterol case — who asserts what about the dietary-cholesterol/egg-to-cardiovascular-risk relationship, on what basis, and where each contestation attaches
type: kb/types/note.md
tags: [eggs-case, position-map, case-root]
---

# Whether dietary cholesterol and egg consumption raise cardiovascular risk

This is the root sub-question of the egg/cholesterol case: does eating dietary cholesterol — and eggs specifically, as a major source — raise cardiovascular-disease (CVD) risk? This note maps the positions and their holders; argument-level detail lives in the linked companion notes. No position here is asserted in this collection's own voice. A structural feature of this case, unlike a single safety-argument chain: the disagreement splits across two evidence tiers (a biomarker link and a hard-clinical-outcome link) that the parties treat differently, and it runs through a guideline body publicly revising its own prior position.

## The institutional positions and their shift

**Prior U.S. Dietary Guidelines (2010 and earlier):** a numeric cap — limit dietary cholesterol to no more than 300 mg/day. Recorded in the later documents that dropped it rather than captured directly (see gaps); the 2015 DGAC states the prior guidelines "recommended that cholesterol intake be limited to no more than 300 milligrams per day" ([DGAC 2015 report](../sources/dgac-2015-scientific-report.md), Part D Ch.1 Q2, verbatim).

**2015 Dietary Guidelines Advisory Committee (the reversal):** dropped the cap, concluding verbatim: "The 2015 DGAC will not bring forward this recommendation because available evidence shows no appreciable relationship between consumption of dietary cholesterol and serum cholesterol... **Cholesterol is not a nutrient of concern for overconsumption.**" ([DGAC 2015 report](../sources/dgac-2015-scientific-report.md), Part D Ch.1 Q2, verbatim). Notably, this conclusion sits inside the report's evidence chapters, not its Executive Summary.

**2015-2020 Dietary Guidelines for Americans (the final policy — a partial, not full, adoption):** dropped the 300 mg/day cap from its quantitative Key Recommendations, but retained qualitative caution: "this change does not suggest that dietary cholesterol is no longer important... individuals should eat as little dietary cholesterol as possible while consuming a healthy eating pattern," reasoning that "adequate evidence is not available for a quantitative limit" ([DGA 2015-2020 final policy](../sources/dietary-guidelines-for-americans-2015-2020.md), Ch.1 Dietary Cholesterol, verbatim). So the final federal policy is more cautious than the "not a nutrient of concern" framing of its own advisory committee — the gap between the two documents is itself a contested point.

**American Heart Association 2019 science advisory (Carson et al.):** a two-tier position, from its abstract (verbatim): observational studies across countries "generally do not indicate a significant association with cardiovascular disease risk," but intervention-study meta-analyses "differ in their findings, most associate intakes of cholesterol that exceed current average levels with elevated total or low-density lipoprotein cholesterol concentrations." It declines to restore a numeric target as impractical and instead directs readers to whole dietary patterns (Mediterranean, DASH) "inherently relatively low in cholesterol" ([AHA 2019 advisory](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md), abstract, verbatim). The advisory's often-cited practical line — that healthy people can include up to one egg/day (two for older people with healthy cholesterol) — is captured only second-hand via an AHA news article, not verified against the advisory's own text (see gaps).

## The epidemiological contestation (hard-outcome tier)

**The positive-association finding — Zhong et al. 2019 (JAMA):** a pooled analysis of 6 US cohorts (29,615 participants) finding a monotonic dose-response: each additional 300 mg dietary cholesterol/day associated with higher incident CVD (adjusted HR 1.17 [95% CI 1.09–1.26]) and all-cause mortality (HR 1.18 [1.10–1.26]); each additional half-egg/day associated with higher CVD (HR 1.06 [1.03–1.10]) — though the egg association "were no longer significant after adjusting for dietary cholesterol consumption," which the authors read as cholesterol being the operative pathway ([Zhong 2019](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md), abstract, verbatim). Their stated policy relevance: "These results should be considered in the development of dietary guidelines and updates." (same, Conclusions, verbatim).

**The null-association findings — two BMJ meta-analyses:**

- **Rong et al. 2013:** "Higher consumption of eggs (up to one egg per day) is not associated with increased risk of coronary heart disease or stroke" (CHD summary RR 0.99 [0.85–1.15] per egg/day, no heterogeneity) ([Rong 2013](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md), abstract, verbatim).
- **Drouin-Chartier et al. 2020:** three large US cohorts plus an updated meta-analysis, "moderate egg consumption (up to one egg per day) is not associated with cardiovascular disease risk overall" (pooled meta RR 0.98 [0.93–1.03]), with an inverse association in Asian cohorts ([Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md), abstract, verbatim).

**A direct source-to-source rebuttal:** Drouin-Chartier's discussion names the Zhong finding and attributes it to method: the positive associations "could be attributable to the lack of simultaneous control for dietary confounders (such as red meat) and body mass index, which could have led to an overestimate of the association" ([Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md), Discussion, verbatim — the paper's own attributed characterization of Zhong, not this note's assessment).

## A contested joint both sides surface: the diabetic subgroup

Even the null-overall meta-analyses report an elevated signal in people with diabetes, of differing strength — a place where the "no association" position is not uniform:

- Rong 2013: diabetic-CHD RR 1.54 [1.14–2.09], nominally significant ([Rong 2013](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md), Results, verbatim).
- Drouin-Chartier 2020: type-2-diabetes subgroup RR 1.25 [0.99–1.59] per egg/day and 1.40 [1.00–1.97] high-vs-low — both touching or crossing the null, weaker than Rong's ([Drouin-Chartier 2020](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md), Results, verbatim).

Both papers flag these subgroup results as warranting caution given small sample sizes.

## The funding and advocacy layer (deployed on both sides)

**The industry-funding critique — Barnard et al. 2019:** a systematic review reporting that egg/poultry-industry-funded intervention studies were far more likely to state conclusions discordant with their own results — a reported net cholesterol increase framed as "favorable" — in 49% of industry-funded vs 13% of non-industry-funded studies ([Barnard 2019](../sources/barnard-2019-industry-funding-cholesterol-research.md), abstract, verbatim). It names the American Egg Board / Egg Nutrition Center as the major present-day funder and flags a Tufts-researchers/DGAC overlap.

**The symmetric disclosure:** this critique is not neutrally situated either. Barnard's own conflict-of-interest block discloses he is "the uncompensated President of the Physicians Committee for Responsible Medicine and the Barnard Medical Center, organizations that promote the use of low-fat, plant-based diets and discourage the use of animal-derived, fatty, and sugary foods," and four of five authors are PCRM-compensated ([Barnard 2019](../sources/barnard-2019-industry-funding-cholesterol-research.md), Declaration of Conflicting Interests, verbatim). The paper itself cautions its finding does not show funding "altered the objective findings of studies... However, the interpretation of those changes may have been affected" (same, Discussion, verbatim). By contrast, Zhong 2019 discloses no industry funding (AHA fellowship, NIH), with some unrelated pharmaceutical COIs among co-authors ([Zhong 2019](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md), disclosures, verbatim). The map records the funding critique and the critic's own advocacy funding side by side; adjudicating whose interest distorted what is out of scope for this collection.

## What depends on what

- The two evidence tiers behave differently. The **biomarker link** (dietary cholesterol intake → serum LDL/total cholesterol) is comparatively less contested: the AHA advisory, the 2015 DGAC (via the AHA/ACC report it cites), and the meta-analyses Barnard cites all accept some intake→LDL effect at above-average intakes. The **hard-outcome link** (cholesterol/egg intake → CVD events) is where the cohort evidence diverges (Zhong positive vs Rong/Drouin-Chartier null).
- The guideline positions rest on how those tiers are weighted. The 2015 DGAC leaned on the observational no-association evidence to drop the cap; the AHA advisory re-emphasized the intervention/biomarker tier while still declining a numeric cap; the final 2015-2020 policy split the difference (no number, retained caution).
- The Zhong–Drouin-Chartier disagreement attaches at the confounding-control joint: whether controlling for red meat and BMI explains away the positive association is the specific contested methodological point.
- The diabetic subgroup is a joint where the null-overall position is internally non-uniform.
- The funding/advocacy layer attaches to all of the above as a meta-level dispute about whose evidence to trust, with disclosed interests on both the egg-defending and egg-critical sides.

## Gaps in this map

- The pre-2015 Dietary Guidelines (the 300 mg/day cap in its own voice) and the 2013 AHA/ACC lifestyle report the DGAC leaned on are not captured — the cap and its rationale enter only through the documents that dropped or cited them.
- The AHA 2019 advisory is captured abstract-only (full text paywalled); its egg-count practical guidance is second-hand via an AHA news article and unverified against primary text — do not cite it as the advisory's own words until repaired.
- The two commentaries JAMA published alongside Zhong 2019 (an accompanying editorial and a "reconsidering the importance" commentary) are not captured, so the immediate expert response to the positive finding is unmapped.
- Egg-industry-funded studies are characterized here only through Barnard's critique; no individual industry-funded study, nor the Egg Nutrition Center's own position, is captured directly.
- This root maps the CVD-risk question; adjacent sub-questions (dietary vs serum cholesterol mechanism, saturated fat as confounder, egg nutrients like choline/lutein) are only touched in passing and merit their own notes.

---

Sources:

- [DGAC 2015 Scientific Report](../sources/dgac-2015-scientific-report.md) — evidence: the "not a nutrient of concern" reversal
- [2015-2020 Dietary Guidelines for Americans (final policy)](../sources/dietary-guidelines-for-americans-2015-2020.md) — evidence: the cap dropped from quantitative recommendations but qualitative caution retained
- [AHA 2019 science advisory (Carson et al.)](../sources/carson-2019-aha-science-advisory-dietary-cholesterol-cvd.md) — evidence: the two-tier observational-vs-intervention position; abstract-only capture
- [Zhong et al. 2019 (JAMA)](../sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md) — evidence: the positive dose-response finding
- [Rong et al. 2013 (BMJ)](../sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md) — evidence: null overall, elevated diabetic-CHD subgroup
- [Drouin-Chartier et al. 2020 (BMJ)](../sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md) — evidence: null overall, and the attributed rebuttal of Zhong
- [Barnard et al. 2019](../sources/barnard-2019-industry-funding-cholesterol-research.md) — evidence: the industry-funding critique and its own advocacy-funding disclosure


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
=== PAIR REVIEW START: kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md :: kb/eggs/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/eggs/notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md :: kb/eggs/notes/COLLECTION.md ===
