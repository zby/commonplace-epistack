---
source: https://www.bmj.com/content/368/bmj.m513
description: Drouin-Chartier et al. 2020 BMJ study of three large US cohorts plus an updated meta-analysis finding no overall association between egg consumption and cardiovascular disease, with a lower risk signal in Asian cohorts and an elevated-risk signal in people with type 2 diabetes.
captured: 2026-07-09
capture: web-fetch
capture_note: "bmj.com blocks automated fetches with a Cloudflare JS challenge (curl to https://www.bmj.com/content/368/bmj.m513 and its full.pdf variant both returned HTTP 403 'Just a moment...' pages, matching the failure mode hit on the companion Rong-2013 capture). The identical open-access full text was retrieved instead from PubMed Central (PMCID PMC7190072, confirmed by NCBI ID-converter against DOI 10.1136/bmj.m513; oa.fcgi records this article as CC BY, no restriction). Unlike the Rong 2013 capture, no standalone main-text PDF was obtainable for this article: Europe PMC's PDF-render endpoint returned 'No PDF file found for pmcid: PMC7190072' and PMC's own oa.fcgi bulk-package (oa_package tgz) pointed at a legacy FTP path that NCBI has since deprecated (readme.txt at ftp.ncbi.nlm.nih.gov/pub/pmc confirms oa_package was moved to a to-be-removed 'deprecated' tree in 2026); the only PDF linked from the PMC article page is a supplementary web-appendix file (droj050974.ww.pdf), not the main text. The sibling file (drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.html, ~278KB) -- the full PMC article-page HTML fetched directly via curl (HTTP 200) -- is therefore the authoritative capture in place of a PDF. It was stripped to plain text with a small Python html.parser script (script not retained; strips script/style/nav/header/footer tags, collapses whitespace) and the resulting text was read in full via the Read tool (2 passes, no gaps), including both main-text data tables (Table 1: cohort dose-response; Table 2: meta-analysis pooled results; Table 3: subgroup meta-analyses). This markdown file quotes the abstract, headline results, and 'what this study adds' box verbatim (wording and effect-size figures are load-bearing) and summarizes the rest in the capturing agent's own words. The web appendix and the 65-item bibliography were not transcribed -- see the sibling HTML file for full detail."
type: ../../lhc/sources/types/epistack-snapshot.md
genre: meta-analysis
tags: [eggs, epidemiology, meta-analysis, open-access, cohort-study]
capture_fidelity: partial-extraction
---

# Egg consumption and CVD risk: three US cohorts + updated meta-analysis (Drouin-Chartier 2020)

Authors: Jean-Philippe Drouin-Chartier, Siyu Chen, Yanping Li, Amanda L Schwab, Meir J Stampfer, Frank M Sacks, Bernard Rosner, Walter C Willett, Frank B Hu, Shilpa N Bhupathiraju
Affiliations: Department of Nutrition, Harvard T H Chan School of Public Health; Department of Epidemiology, Harvard T H Chan School of Public Health; Channing Division of Network Medicine, Brigham and Women's Hospital, Harvard Medical School; Department of Biostatistics, Harvard T H Chan School of Public Health; Boston, MA, USA
Citation: BMJ 2020;368:m513, doi:10.1136/bmj.m513, published 4 March 2020 (accepted 13 January 2020)
Source (paywalled landing page, Cloudflare-gated for automated fetches): https://www.bmj.com/content/368/bmj.m513
Open-access mirror used for capture: PubMed Central PMC7190072 (https://pmc.ncbi.nlm.nih.gov/articles/PMC7190072/)
License: Creative Commons Attribution (CC BY 4.0), per the article's own copyright statement ("(c) Author(s) (or their employer(s)) 2019. Re-use permitted under CC BY... Published by BMJ") and confirmed by PMC's oa.fcgi record
Systematic review registration: PROSPERO CRD42019129650
Original artifact: sibling file `drouin-chartier-2020-egg-consumption-cvd-cohorts-meta-analysis.html` (PMC article-page HTML, authoritative capture in place of a PDF — see `capture_note`)

## Abstract (verbatim)

> **Objective** To evaluate the association between egg intake and cardiovascular disease risk among women and men in the United States, and to conduct a meta-analysis of prospective cohort studies.
>
> **Design** Prospective cohort study, and a systematic review and meta-analysis of prospective cohort studies.
>
> **Setting** Nurses' Health Study (NHS, 1980-2012), NHS II (1991-2013), Health Professionals' Follow-Up Study (HPFS, 1986-2012).
>
> **Participants** Cohort analyses included 83 349 women from NHS, 90 214 women from NHS II, and 42 055 men from HPFS who were free of cardiovascular disease, type 2 diabetes, and cancer at baseline.
>
> **Main outcome measures** Incident cardiovascular disease, which included non-fatal myocardial infarction, fatal coronary heart disease, and stroke.
>
> **Results** Over up to 32 years of follow-up (>5.54 million person years), 14 806 participants with incident cardiovascular disease were identified in the three cohorts. Participants with a higher egg intake had a higher body mass index, were less likely to be treated with statins, and consumed more red meats. Most people consumed between one and less than five eggs per week. In the pooled multivariable analysis, consumption of at least one egg per day was not associated with incident cardiovascular disease risk after adjustment for updated lifestyle and dietary factors associated with egg intake (hazard ratio for at least one egg per day v less than one egg per month 0.93, 95% confidence interval 0.82 to 1.05). In the updated meta-analysis of prospective cohort studies (33 risk estimates, 1 720 108 participants, 139 195 cardiovascular disease events), an increase of one egg per day was not associated with cardiovascular disease risk (pooled relative risk 0.98, 95% confidence interval 0.93 to 1.03, I2=62.3%). Results were similar for coronary heart disease (21 risk estimates, 1 411 261 participants, 59 713 coronary heart disease events; 0.96, 0.91 to 1.03, I2=38.2%), and stroke (22 risk estimates, 1 059 315 participants, 53 617 stroke events; 0.99, 0.91 to 1.07, I2=71.5%). In analyses stratified by geographical location (P for interaction=0.07), no association was found between egg consumption and cardiovascular disease risk among US cohorts (1.01, 0.96 to 1.06, I2=30.8%) or European cohorts (1.05, 0.92 to 1.19, I2=64.7%), but an inverse association was seen in Asian cohorts (0.92, 0.85 to 0.99, I2=44.8%).
>
> **Conclusions** Results from the three cohorts and from the updated meta-analysis show that moderate egg consumption (up to one egg per day) is not associated with cardiovascular disease risk overall, and is associated with potentially lower cardiovascular disease risk in Asian populations.
>
> **Systematic review registration** PROSPERO CRD42019129650.

## Section structure

1. Introduction — background on dietary-cholesterol guidance (notes the 2015 US Dietary Guidelines for Americans dropped the 300 mg/day cholesterol cap), summary of the "intense debate" in prior literature (conflicting cohort and meta-analysis findings cited), and the study's stated rationale (repeated diet measures over up to 32 years; extending Hu et al. 1999's earlier NHS/HPFS analysis with ~10x the events and the added NHS II cohort; plus a food-replacement modeling analysis and an updated systematic review/meta-analysis).
2. Methods
   - Cohort analyses: study population (NHS, NHS II, HPFS descriptions and exclusion criteria), egg-intake assessment (validated FFQ, deattenuated correlation 0.77 in women / 0.80 in men vs weighed diet records), incident-CVD ascertainment (WHO MI criteria, National Survey of Stroke criteria, physician-reviewed subtyping), covariate assessment, statistical methods (Cox models, 3 progressively adjusted models, cumulative-average diet updating, linear-trend testing, food-substitution modeling, E-value analysis for unmeasured confounding)
   - Systematic review and meta-analysis methods: PRISMA-guided search (PubMed/Embase/Web of Science to 6 Aug 2019), PROSPERO-registered protocol, Newcastle-Ottawa bias assessment, random-effects pooling, I² heterogeneity per Cochrane Handbook thresholds, meta-regression for heterogeneity sources, Begg/Egger publication-bias tests
   - Patient and public involvement statement (none)
3. Results
   - Cohort analyses: descriptive characteristics, model 1-3 pooled hazard ratios for total CVD/CHD/stroke (Table 1), sensitivity analyses (7-category exposure, total vs whole egg intake, diet-updating-stopped analyses, Alternative Healthy Eating Index adjustment), E-value calculations, type 2 diabetes interaction subgroup, food-substitution modeling (Table/Fig 3, referenced not reproduced)
   - Systematic review and meta-analysis: 763 studies screened -> 28 included (Table 2 pooled results by outcome; Table 3 prespecified subgroup meta-analyses by region/sex/follow-up/study size/risk of bias/dietary assessment method), diabetic-subgroup meta-analysis
4. Discussion
   - Principal findings
   - Strengths, limitations, and interpretation in relation to other studies (extended comparison against the Lifetime Risk Pooling Project/Zhong et al. 2019 JAMA positive-association finding, the EPIC cohort's borderline inverse CHD finding, and the China Kadoorie Biobank's inverse finding, with the authors' own critique of each)
   - Strengths and weaknesses of the study
   - Conclusions and policy implications
5. "What is already known on this topic" / "What this study adds" boxes (verbatim, see below)
Tables — Table 1 (pooled cohort dose-response hazard ratios), Table 2 (meta-analysis pooled relative risks by outcome, general population and diabetic subgroup), Table 3 (prespecified subgroup meta-analyses)
Web appendix — supplementary methods/figures/tables (droj050974.ww.pdf, linked from the PMC page but not itself captured here)
References — 65 numbered citations (not reproduced; see sibling HTML)

## Key findings (verbatim where load-bearing)

**Pooled three-cohort headline result (fully adjusted model 3):**
> "After we accounted for updated lifestyle and dietary characteristics associated with egg intake (model 3; table 1), the association seemed to be reversed, but remained non-significant (pooled hazard ratio 0.93, 95% confidence interval 0.82 to 1.05). When we examined coronary heart disease and stroke separately while accounting for updated lifestyle and diet covariates (model 3; table 1), we found no association with risk among those who consumed at least one egg per day compared with those who consumed less than one egg per month (0.90, 0.77 to 1.05 for coronary heart disease; 0.99, 0.81 to 1.22 for stroke)."

**Updated meta-analysis headline result:**
> "The meta-analysis for the association between egg consumption and risk of cardiovascular disease for each one egg per day increase comprised 33 risk estimates, 1 720 108 participants, and 139 195 events (fig 1). The pooled relative risk for cardiovascular disease for one egg per day increase was 0.98 (95% confidence interval 0.93 to 1.03). Similarly, people in the highest category of egg consumption were not at a higher risk of cardiovascular disease compared with people with low egg intake (0.99, 0.93 to 1.06; table 2). Meta-analyses of the association between egg consumption and risk of coronary heart disease, stroke, and composite of cardiovascular disease provided similar results (table 2)."

**Regional heterogeneity (the Asian-cohort inverse-association signal):**
> "An increase of one egg per day was associated with a lower risk of cardiovascular disease among studies conducted in Asia (relative risk 0.92, 95% confidence interval 0.85 to 0.99), but not among studies conducted in the US (1.01, 0.96 to 1.06) or Europe (1.05, 0.92 to 1.19; table 3)."
The paper attributes most of this regional heterogeneity to the China Kadoorie Biobank cohort and discusses residual confounding by urban/rural socioeconomic gradient as a likely partial explanation, cautioning that "the inverse association observed in the meta-analysis among Asian cohorts needs to be interpreted cautiously."

**Type 2 diabetes subgroup (elevated-risk signal, parallel to Rong 2013's diabetic-CHD finding):**
> "When we restricted the meta-analysis of egg consumption and cardiovascular disease risk to people with type 2 diabetes only (table 2), the pooled relative risk for each egg per day increase was 1.25 (95% confidence interval 0.99 to 1.59) and the pooled relative risk for high versus low intake was 1.40 (1.00 to 1.97). Evidence of considerable heterogeneity existed between studies."
Note both diabetic-subgroup confidence intervals include or nearly touch 1.0 (1.25 [0.99-1.59] is not nominally significant at the 0.05 level; 1.40 [1.00-1.97] touches the null at its lower bound) — a weaker/more equivocal signal than Rong 2013's diabetic-CHD estimate (RR 1.54, 1.14 to 2.09).

**"What is already known on this topic" (verbatim box):**
> "The association between egg consumption and cardiovascular disease risk has been a topic of intense debate during the past decade. Findings from previous studies on egg consumption and risk of cardiovascular disease have been inconclusive."

**"What this study adds" (verbatim box):**
> "Results from this cohort study and updated meta-analysis show that moderate egg consumption (up to one egg per day) is not associated with cardiovascular disease risk overall. Results were similar for coronary heart disease and stroke. Egg consumption seems to be associated with a slightly lower cardiovascular disease risk among Asian cohorts."

**Discussion's explicit engagement with the contrary Zhong et al. 2019 JAMA finding:**
> "...a recent study conducted in the Lifetime Risk Pooling Project, which comprises 30 000 people from six prospective US cohorts followed for 17.5 years, reported a positive association between egg consumption and cardiovascular disease risk; this finding reignited the debate on eggs, dietary cholesterol, and cardiovascular health. In that study, each additional 0.5 egg per day increase was associated with a higher risk of coronary heart disease (hazard ratio 1.07, 95% confidence interval 1.01 to 1.12) and stroke (1.10, 1.03 to 1.18). The observed positive associations at such low intakes could be attributable to the lack of simultaneous control for dietary confounders (such as red meat) and body mass index, which could have led to an overestimate of the association."
This is the paper's own attributed characterization of the Zhong/JAMA study (a separate source in this collection's cluster), not this snapshot's independent assessment.

## Notes on capture

The bmj.com landing page and its `.full.pdf` path both returned Cloudflare "Just a moment..." challenge pages (HTTP 403) to automated fetch, matching the failure mode on the companion Rong-2013 capture. Unlike Rong 2013, no standalone article PDF was obtainable via PMC/Europe PMC for this article (see `capture_note`); the sibling HTML file (the full PMC article page, fetched with HTTP 200) is the authoritative original artifact instead. It was mechanically stripped to plain text (python3 html.parser) and read in full (2 passes, no gaps), including Tables 1-3 (cohort dose-response, meta-analysis pooled results, subgroup meta-analyses). The web appendix (droj050974.ww.pdf) and the 65-item bibliography were not transcribed into this markdown file — see the sibling HTML for that detail. All content above is either a direct quote (marked) or the capturing agent's own-words summary.
