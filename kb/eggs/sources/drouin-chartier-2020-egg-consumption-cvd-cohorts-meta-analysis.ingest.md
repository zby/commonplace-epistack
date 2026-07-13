---
description: "Ingest of Drouin-Chartier 2020 BMJ study (three Harvard cohorts + meta-analysis): no overall egg-CVD association, lower risk in Asian cohorts, equivocal elevated risk in type 2 diabetes."
source_snapshot: "kb/eggs/sources/drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md"
ingested: "2026-07-09"
type: ../../lhc/sources/types/epistack-ingest-report.md
domains: [egg-cvd-epidemiology, meta-analysis, dietary-cholesterol, no-association-cluster]
---

# Ingest: Egg consumption and CVD risk: three US cohorts + meta-analysis (Drouin-Chartier 2020)

Source: drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md
Captured: 2026-07-09
From: https://www.bmj.com/content/368/bmj.m513 (paywalled/Cloudflare-gated landing page; content retrieved via PMC7190072)

## Classification

Genre: meta-analysis -- a peer-reviewed, PROSPERO-registered study combining a primary analysis of three large Harvard prospective cohorts (Nurses' Health Study, NHS II, Health Professionals' Follow-Up Study; 215,618 combined participants, up to 32 years follow-up) with a PRISMA-guided systematic review and updated meta-analysis of 28 studies. As with the companion Rong 2013 capture in this collection, the available `source_type` enum has no distinct value for "meta-analysis/systematic review" as opposed to a primary study or a design proposal; `scientific-paper` is again the nearest fit but under-distinguishes a hybrid primary-analysis-plus-meta-analysis paper from either a pure meta-analysis or a pure cohort study -- reinforcing the type-gap flagged in the Rong 2013 ingest as a candidate backlog item once a second case surfaces the same gap.
Domains: egg-cvd-epidemiology, meta-analysis, dietary-cholesterol, no-association-cluster
Author: Jean-Philippe Drouin-Chartier (first/corresponding author, Harvard T H Chan School of Public Health postdoctoral fellow) with a senior-author group including Frank B Hu and Walter C Willett -- long-established Harvard cardiovascular-nutrition epidemiologists whose earlier work (Hu et al. 1999 JAMA) this paper explicitly updates and extends. NIH-funded (multiple grants listed); several authors disclose funding-adjacent industry relationships outside the submitted work (e.g. dairy-industry speaker honorariums, walnut-commission research support) which the paper itself discloses per ICMJE requirements.

## Summary

This 2020 BMJ paper combines (a) a primary analysis of three large US prospective cohorts (NHS, NHS II, HPFS; 14,806 incident CVD cases over up to 32 years) and (b) an updated PRISMA/PROSPERO-registered systematic review and meta-analysis of 28 prospective cohort studies (33 risk estimates, 1,720,108 participants, 139,195 events). Both components converge on the same headline finding: no significant association between moderate egg consumption (up to one egg/day) and cardiovascular disease risk overall (cohort HR 0.93, 95% CI 0.82-1.05; meta-analysis pooled RR 0.98, 0.93-1.03). The meta-analysis surfaces two departures from this null: a statistically significant inverse association in Asian cohorts specifically (RR 0.92, 0.85-0.99, driven substantially by the China Kadoorie Biobank and discussed by the authors as likely confounded by urban/rural socioeconomic gradient), and a borderline elevated-risk signal restricted to people with type 2 diabetes (per-egg/day RR 1.25, 0.99-1.59; high-vs-low RR 1.40, 1.00-1.97 — both with confidence intervals touching or nearly touching the null, i.e. weaker than a nominally significant finding). The paper explicitly engages with and offers a critique of the contrary positive-association finding from Zhong et al. 2019 (JAMA, Lifetime Risk Pooling Project), attributing that study's positive finding to inadequate confounder control.

## Connections Found

This paper is the strongest member of the null-association pole and, uniquely in this collection, a *named rebuttal*: its discussion engages Zhong et al. 2019 directly, attributing the disagreement to design differences rather than to error. That lets the casebook cite the rebuttal to its holder instead of manufacturing one, which is exactly how the Zhong-vs-null-meta-analyses note is built. It is also one of the two sources that surface the diabetic-subgroup signal — at RR 1.25-1.40 with confidence intervals touching the null, notably weaker than Rong 2013's RR 1.54 (1.14-2.09) — which is the contested joint the diabetic-subgroup note maps.

The hybrid design is worth keeping visible: this is a primary analysis of three Harvard cohorts *plus* an updated meta-analysis of 28 studies, and the cohorts it pools are not independent of the ones Rong 2013 pooled. The null pole is therefore not three arm's-length replications.

- [Zhong 2019 versus the null-association meta-analyses](../notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md) — derived-from: the named rebuttal of Zhong 2019 and its stated grounds
- [The diabetic subgroup as a contested joint in the egg/cholesterol evidence](../notes/diabetic-subgroup-as-a-contested-joint.md) — evidence: the weaker, more equivocal diabetic-subgroup estimate
- [Whether dietary cholesterol and egg consumption raise cardiovascular risk](../notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md) — evidence: the most recent large-scale null finding
- [rong-2013-egg-chd-stroke-dose-response-meta-analysis.md](./rong-2013-egg-chd-stroke-dose-response-meta-analysis.md) — compares-with: the earlier null meta-analysis this paper updates, with overlapping cohorts and a shared senior author

## Extractable Value

1. **The two-pronged headline null result: cohort HR 0.93 (0.82-1.05) and meta-analysis pooled RR 0.98 (0.93-1.03), both for up to one egg/day** -- the most recent, largest-scale "no association" data point in this case; directly usable as the evidentiary anchor for the same casebook note the Rong 2013 ingest recommends, strengthening it with a 2020 update. [quick-win]
2. **The regional-heterogeneity finding (Asia RR 0.92 [0.85-0.99] vs US 1.01 [0.96-1.06] vs Europe 1.05 [0.92-1.19]), paired with the authors' own attributed explanation (urban/rural socioeconomic confounding in the China Kadoorie Biobank) and their explicit caution that "the inverse association observed in the meta-analysis among Asian cohorts needs to be interpreted cautiously"** -- gives a casebook note a specific, source-attributed complication of the "no association" headline that is distinct from (and more geographically specific than) anything in Rong 2013. [deep-dive]
3. **The type 2 diabetes subgroup finding (RR 1.25 [0.99-1.59] per egg/day; RR 1.40 [1.00-1.97] high-vs-low), with confidence intervals that touch or nearly touch the null** -- directly comparable and contrastable with Rong 2013's stronger diabetic-CHD signal (RR 1.54, 1.14-2.09); useful for a casebook sub-question tracking whether the diabetic-subgroup signal has strengthened, weakened, or stayed equivocal across the two papers' 7-year gap. [deep-dive]
4. **The paper's own attributed critique of Zhong et al. 2019 JAMA's contrary positive-association finding ("The observed positive associations at such low intakes could be attributable to the lack of simultaneous control for dietary confounders (such as red meat) and body mass index")** -- lets a casebook note represent this specific point of disagreement with correct attribution (this paper's stated view of that study) once Zhong et al. is captured, rather than the casebook author synthesizing the disagreement itself. [quick-win]
5. **The food-substitution modeling result (replacing one egg/day with processed red meat, unprocessed red meat, or full-fat milk was associated with higher CVD risk: HR 1.15, 1.10, and 1.11 respectively; other substitutions were null)** -- a distinct, quantified finding orthogonal to the main egg-vs-no-egg question, relevant if the casebook eventually treats "eggs vs. specific alternative foods" as its own sub-question rather than "eggs in isolation." [just-a-reference]
6. **Explicit E-value analysis for unmeasured confounding (an unmeasured confounder would need risk ratio >=1.28-1.43 with both exposure and outcome to shift the null result)** -- gives a casebook note or connect-report a concrete, source-attributed basis for characterizing how robust this paper's own null finding is to unmeasured confounding, useful when weighing it against studies that lack comparable sensitivity analysis. [just-a-reference]

## Limitations (our opinion)

As a scientific paper (hybrid primary cohort analysis plus meta-analysis), the load-bearing limitation for casebook purposes is what the cohort component's own population represents: NHS, NHS II, and HPFS are composed of US health professionals (nurses and other health professionals), a population the authors themselves flag as possibly non-generalizable, and one with generally low observed egg intake (means of 0.18-0.42 egg/day at baseline; only 1.24% of participants consumed at least one egg/day at the 1998-99 midpoint) -- meaning even a robust null finding in this cohort component says relatively little about higher-intake populations or diets, a scope limitation a casebook note should preserve rather than generalize past. Second, the meta-analysis component inherits the same observational-epidemiology confounding-cannot-be-ruled-out limitation flagged in the Rong 2013 ingest, and this paper is more explicit than Rong 2013 about applying that critique symmetrically -- it turns essentially the same confounding argument it uses against Zhong et al. 2019's positive finding onto the China Kadoorie Biobank's inverse finding (residual socioeconomic confounding), but notably does not apply equivalent scrutiny to its own US/European null findings, which a stance-neutral casebook note should flag as an asymmetry in how the source treats confounding-based critique of studies that disagree with its own conclusion versus studies that agree with it. Third, both the diabetic-subgroup and Asian-cohort findings rest on considerable between-study heterogeneity (I2 up to 71.5% for stroke overall, "considerable heterogeneity" explicitly noted for the diabetic subgroup) -- a casebook note should not treat either subgroup point estimate as a settled, low-uncertainty finding on the same footing as the low-heterogeneity US/low-risk-of-bias headline results.

## Recommended Next Action

Phase 3 (casebook rebuild): write stance-neutral notes per `kb/work/rebuild-from-scratch/README.md` coverage anchors, then rewrite this section to name this source's durable role and link the notes that rest on it.


Nothing outstanding for this source. One standing caution the casebook records: the cohorts pooled here overlap with those Rong 2013 pooled, and the two papers share a senior author, so the null pole is not an independent convergence of three studies.

