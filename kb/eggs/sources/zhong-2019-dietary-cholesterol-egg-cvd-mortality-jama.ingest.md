---
description: "Ingest of Zhong et al. 2019 JAMA: pooled six-cohort study finding dose-response positive associations of dietary cholesterol/egg consumption with CVD and mortality -- the positive-association pole."
source_snapshot: "kb/eggs/sources/zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md"
ingested: "2026-07-09"
type: ../../sources/types/ingest-report.md
source_type: scientific-paper
domains: [egg-cholesterol-debate, cardiovascular-risk, observational-cohort, dose-response]
---

# Ingest: Dietary Cholesterol or Egg Consumption and Incident Cardiovascular Disease and Mortality

Source: zhong-2019-dietary-cholesterol-egg-cvd-mortality-jama.md
Captured: 2026-07-09
From: https://jamanetwork.com/journals/jama/fullarticle/2728487 (paywalled beyond abstract; fuller text captured via PMC, itself not Open Access -- see snapshot `capture_note`)

## Classification

Type: scientific-paper -- individual-participant-data pooled analysis of six US prospective cohorts (part of the Lifetime Risk Pooling Project), peer-reviewed and published in JAMA with full methodology, statistical models, and citations.
Domains: egg-cholesterol-debate, cardiovascular-risk, observational-cohort, dose-response
Author: Victor W. Zhong and colleagues, Northwestern University Feinberg School of Medicine, with the study government/academic-funded (AHA fellowship, NIH/NHLBI, Northwestern, federal Jackson Heart Study contracts) and no disclosed egg- or food-industry funding. This is the canonical "positive association, re-opened the debate" data point in the case: the study most credited (per the task brief and multiple secondary sources found in search, e.g. Harvard's Nutrition Source commentary) with reigniting cholesterol/egg controversy after several 2010s meta-analyses had trended reassuring.

## Summary

Pooling individual-level diet and outcome data across six long-running US cohorts (ARIC, CARDIA, FHS, FOS, JHS, MESA; 29,615 participants, median 17.5-year follow-up), this study found that each additional 300 mg/day of dietary cholesterol was associated with a significant 17-18% relative increase in incident CVD and all-cause mortality (adjusted HR 1.17 and 1.18 respectively), and each additional half-egg/day with a significant 6-8% relative increase (adjusted HR 1.06 and 1.08). The dose-response relationship was monotonic across the observed range, not threshold- or U-shaped. A key secondary finding is that egg consumption's association with outcomes became non-significant once dietary cholesterol was added to the same model -- the authors interpret this as evidence that cholesterol content, specifically, is egg consumption's operative mechanism, not some other nutrient in eggs. The authors explicitly frame their result as contradicting prior heterogeneous/null meta-analyses and recommend it "be considered in the development of dietary guidelines and updates" -- a direct, if diplomatically worded, challenge to the 2015-2020 Dietary Guidelines for Americans' removal of the 300 mg/day dietary cholesterol cap.

## Connections Found

Zhong 2019 is the source that reopened the case: an individual-participant-data pooled analysis of six US cohorts reporting a positive dose-response association after a decade of reassuring syntheses. It is the positive pole of the epidemiological dispute, and its own Discussion supplies the attributable *reason* for the disagreement — it ascribes prior null findings partly to residual confounding and shorter follow-up. The casebook's dispute note is built from that exchange: Zhong's stated grounds on one side, Drouin-Chartier's named rebuttal on the other, with the map itself not adjudicating.

The genre distinction the shipped type system cannot express sits exactly on the axis of this dispute: this is a pooled analysis of primary cohort data, while Rong 2013 and Drouin-Chartier 2020 are syntheses of the published literature. All three carry `source_type: scientific-paper`.

No connection is drawn to Barnard 2019's industry-funding critique: Zhong discloses no industry funding and is not among the studies that analysis characterises.

- [The Zhong-2019 positive finding versus the null-association meta-analyses](../notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md) — derived-from: the positive dose-response finding and Zhong's own account of why the prior literature differs
- [The diabetic subgroup as a contested joint in the egg/cholesterol evidence](../notes/diabetic-subgroup-as-a-contested-joint.md) — evidence: the positive-pole reading of the diabetic signal
- [Whether dietary cholesterol and egg consumption raise cardiovascular risk](../notes/whether-dietary-cholesterol-and-eggs-raise-cardiovascular-risk.md) — evidence: the principal positive-association finding in the case
- [rong-2013-egg-chd-stroke-dose-response-meta-analysis.md](./rong-2013-egg-chd-stroke-dose-response-meta-analysis.md) — compares-with: the null meta-analysis pole this paper positions itself against
- [drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md](./drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.md) — compares-with: the null synthesis that rebuts this paper by name

## Extractable Value

1. **The canonical, precisely quotable positive-association evidence, with exact HR/ARD figures for both a cholesterol-per-300mg and an egg-per-half-egg exposure metric** -- directly usable as the sourced "positive association" pole in a casebook note mapping this case's central contested question (does dietary cholesterol/egg consumption raise CVD/mortality risk), since the note needs precise, attributable numbers rather than a paraphrase. [quick-win]
2. **A methodologically explicit self-positioning against the prior reassuring-meta-analysis literature**, naming residual confounding, shorter follow-up, and cohort heterogeneity as reasons the authors believe earlier work missed this association -- gives a casebook note the study's own stated account of *why* it disagrees with Rong 2013 and (chronologically later, so not engaged in-paper) Drouin-Chartier 2020, useful for a note structured around methodological cruxes rather than just competing headline numbers. [deep-dive]
3. **A within-paper mediation-style finding (egg association attenuates to non-significance once cholesterol is added to the model)** -- lets a casebook note represent the paper's own claim about *mechanism* (cholesterol content, not some other egg nutrient, is doing the work) as a distinct, attributable sub-claim from the topline dose-response result. [quick-win]
4. **An explicit policy-facing conclusion** ("these results should be considered in the development of dietary guidelines and updates") -- directly relevant if the casebook eventually maps how this study fed into, or was cited in, subsequent Dietary Guidelines for Americans cycles or committee reports (a natural link target once a guideline-history note exists). [experiment]
5. **A fully disclosed, non-industry funding profile** (AHA fellowship, NIH/NHLBI, academic/federal Jackson Heart Study contracts) -- useful as a direct comparison point if a casebook note ever needs to show that the positive-association finding does *not* come from an industry-funded study, which is relevant context for readers encountering the industry-funding-critique cluster (Barnard 2019) and might otherwise wonder whether funding bias runs in only one direction in this literature. [just-a-reference]

## Limitations (our opinion)

As an observational pooled-cohort study, its central limitation is the one the paper's own Limitations section already names last and most importantly: it "cannot establish causality" -- egg/cholesterol consumers in these cohorts likely differ from non-consumers on unmeasured or imperfectly-measured lifestyle and dietary confounders, and the paper's claim to have addressed this via "comprehensive assessment" of covariates is a comparative, not absolute, claim -- prior meta-analyses (Rong 2013, Drouin-Chartier 2020) used comparable adjustment strategies and reached different conclusions, so the confounding-control explanation this paper offers for the discrepancy is the authors' own interpretation, not an independently adjudicated finding, and a casebook note should attribute it as such rather than repeat it as settled. Second, self-reported diet data (food-frequency-questionnaire-style instruments, measured only once per participant across up to several decades of follow-up in some cohorts) carry substantial, and differential, measurement error across the six harmonized cohorts -- the paper's own sensitivity analyses (censoring at different follow-up points) only partially address this, and do not address systematic misreporting bias. Third, the study is not designed to, and does not, adjudicate between the competing positions this casebook needs to map neutrally -- it is one data point (a strong one, given its sample size and follow-up length) in an active methodological disagreement about how to correctly control confounding in cholesterol/CVD cohort research, not a resolution of that disagreement.

## Recommended Next Action

The casebook notes this ingest proposed now exist. The dispute note is structured, as this ingest recommended, around the methodological cruxes the sources themselves name (follow-up length, confounding adjustment, cohort composition) rather than presenting the disagreement as unexplained.

Nothing outstanding for this source.
