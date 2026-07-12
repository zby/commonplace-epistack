---
description: "Ingest of Rong 2013 BMJ meta-analysis: no overall egg-CHD/stroke association, but elevated CHD risk in diabetics (RR 1.54) and reduced hemorrhagic-stroke risk (RR 0.75) in subgroups."
source_snapshot: "kb/eggs/sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.md"
ingested: "2026-07-09"
type: ../../sources/types/ingest-report.md
source_type: scientific-paper
domains: [egg-cvd-epidemiology, meta-analysis, dietary-cholesterol, no-association-cluster]
---

# Ingest: Egg consumption and CHD/stroke: dose-response meta-analysis (Rong 2013)

Source: rong-2013-egg-chd-stroke-dose-response-meta-analysis.md
Captured: 2026-07-09
From: https://www.bmj.com/content/346/bmj.e8539 (paywalled/Cloudflare-gated landing page; content retrieved via PMC3538567)

## Classification

Type: scientific-paper -- a peer-reviewed dose-response meta-analysis of 8 prospective cohort studies (17 reports), published in BMJ's Research section, with an author-declared methodology (MOOSE reporting standard, Newcastle-Ottawa quality assessment, restricted-cubic-spline non-linearity testing). No enum value fits this precisely as "systematic review/meta-analysis of primary studies" rather than a primary study itself, but `scientific-paper` is the nearest fit among the available `source_type` values (peer-reviewed, has methodology/data/citations) -- flagging this as a possible type-gap: the enum has no `meta-analysis` or `systematic-review` category distinct from a primary study, which matters for this case since several planned captures (this one, Drouin-Chartier 2020) are meta-analyses whose evidentiary weight and limitations differ systematically from a single-cohort primary study.
Domains: egg-cvd-epidemiology, meta-analysis, dietary-cholesterol, no-association-cluster
Author: Ying Rong et al., split affiliation between Huazhong University of Science and Technology (Wuhan, China) and Harvard School of Public Health (senior co-author Frank B Hu, a leading cardiovascular-nutrition epidemiologist whose group also authored the companion Drouin-Chartier 2020 paper in this collection). Funded by Chinese national science grants; authors declare no competing interests via ICMJE disclosure.

## Summary

This 2013 BMJ dose-response meta-analysis pools 8 prospective cohort studies (5 US, 3 Japanese; 263,938 participants for the CHD analysis, 210,404 for the stroke analysis) to test whether egg consumption predicts coronary heart disease or stroke risk. The headline finding is a null association for both outcomes at up to one egg/day: RR 0.99 (0.85-1.15) per additional egg/day for CHD, and RR 0.91 (0.81-1.02) for stroke, both with zero measured heterogeneity (I2=0%) and no evidence of publication bias. Prespecified subgroup analyses surface two statistically significant departures from the null: among diabetic populations, high vs. low egg consumption carries an elevated CHD risk (RR 1.54, 95% CI 1.14-2.09), and higher egg intake predicts a lower risk of hemorrhagic stroke specifically (RR 0.75, 0.57-0.99) — while ischemic stroke and diabetic-stroke subgroups remain null. The authors frame both subgroup findings as tentative, citing the small number of studies contributing to each and calling for replication.

## Connections Found

Rong 2013 is the earlier of the two null-association meta-analyses and the one whose diabetic-subgroup result is *nominally significant* (RR 1.54, 1.14-2.09) where its successor's is equivocal. That asymmetry is the substance of the diabetic-subgroup note: the two sources on the same side of the headline question disagree about the strength of the one signal that survives inside it.

Its relationship to Drouin-Chartier 2020 is not arm's-length replication — the two share a senior author (Frank B. Hu) and overlapping cohorts — which the casebook records rather than treating the null pole as an independent convergence of evidence.

- [The diabetic subgroup as a contested joint in the egg/cholesterol evidence](../notes/diabetic-subgroup-as-a-contested-joint.md) — evidence: the stronger, nominally significant diabetic-subgroup estimate
- [The Zhong-2019 positive finding versus the null-association meta-analyses](../notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md) — evidence: the null pole's earlier and methodologically explicit member
- [Whether dietary cholesterol and egg consumption raise cardiovascular risk](../notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md) — evidence: no overall CHD/stroke association on a dose-response synthesis of 8 cohorts
- [drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md](./drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md) — compares-with: the successor synthesis, non-independent of this one

## Extractable Value

1. **The two null headline effect estimates (CHD RR 0.99 [0.85-1.15]; stroke RR 0.91 [0.81-1.02]), both with I2=0% heterogeneity and no publication-bias signal** -- the strongest, most citable "no association" data point available pre-2020 for this case's core contested question; directly usable as the evidentiary anchor for a casebook note establishing the no-association position with attribution. [quick-win]
2. **The diabetic-population CHD subgroup finding (RR 1.54, 1.14-2.09, P=0.01)** -- a specific, quantified, nominally-significant departure from the null that a casebook note should represent as a genuine complication of the "no association" headline rather than being smoothed away by it; useful for a sub-question specifically about whether the null result generalizes to at-risk populations. [quick-win]
3. **The hemorrhagic-stroke inverse finding (RR 0.75, 0.57-0.99, P=0.04) with the paper's own proposed mechanism (low serum cholesterol -> arterial-wall necrosis/reduced platelet aggregability)** -- a second, less-discussed subgroup result; relevant to any casebook sub-question distinguishing stroke subtypes rather than treating "stroke" as monolithic. [deep-dive]
4. **The paper's own methodological self-description as addressing "controversial" prior findings, plus its explicit list of candidate explanations for a null overall result (modest dietary-cholesterol-to-serum-cholesterol linkage, competing beneficial egg nutrients, confounding structure that the authors argue biases toward finding an association, not masking one)** -- gives a casebook note argumentative material for representing the mechanistic reasoning behind the null-association position, not just the number. [deep-dive]
5. **Explicit Newcastle-Ottawa quality assessment (all 8 included studies scored 6.5-9 of 9, "high quality", mean 7.6) and Begg/Egger publication-bias tests (both P>0.05)** -- gives a casebook note or connect-report a concrete basis for characterizing this meta-analysis's own evidentiary strength, useful when weighing it against later or contrary studies. [just-a-reference]
6. **The paper's stated limitations (self-reported FFQ measurement error, uncontrolled egg size/cooking method, residual confounding by education and other diet correlates of egg intake, small subgroup sample sizes)** -- directly usable in a casebook note's own "what does this evidence not settle" framing, since the authors' own limitations list substantially matches what a stance-neutral casebook would want to flag independently. [just-a-reference]

## Limitations (our opinion)

As a scientific paper (meta-analysis of prospective cohort studies), the load-bearing limitation for casebook purposes is what wasn't tested: this is observational epidemiology throughout, so even a null headline finding with zero measured heterogeneity cannot rule out confounding that biases the estimate toward the null -- the same residual-confounding critique the authors themselves apply to at least one other study cited in their discussion (the Australian-Aborigine cohort finding elevated risk) applies symmetrically to their own pooled null estimate, though the paper does not explicitly turn that critique on itself. Second, both statistically significant subgroup findings (diabetic CHD, hemorrhagic stroke) rest on very few contributing studies (2-4 reports each) and the authors themselves flag this as reason for caution -- a casebook note should preserve that caveat rather than presenting either subgroup RR with the same evidentiary weight as the primary null result. Third, the paper's search cutoff is June 2012, predating a decade of subsequent large-cohort evidence (including the companion Drouin-Chartier 2020 paper and the JAMA Zhong et al. 2019 study, both captured in this collection) -- a casebook note should treat this as one data point in the cluster's chronology, not the final word, and should not read this paper as having addressed or rebutted findings published after it.

## Recommended Next Action

The casebook notes this ingest proposed now exist. The null pole is mapped with the diabetic-subgroup and stroke-subtype complications as separately attributed sub-claims rather than folded into the headline, and the positive-association pole (Zhong 2019) is captured and mapped against it.

Nothing outstanding for this source. One standing caution the casebook carries: this paper's search cutoff is June 2012, so it neither addresses nor rebuts anything published after it — including Zhong 2019.
