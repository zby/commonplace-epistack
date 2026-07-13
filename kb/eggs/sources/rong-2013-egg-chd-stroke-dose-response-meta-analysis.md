---
source: https://www.bmj.com/content/346/bmj.e8539
description: Rong et al. 2013 BMJ dose-response meta-analysis of 8 cohort studies finding no overall association between egg consumption and CHD or stroke, but an elevated CHD risk in diabetics and reduced hemorrhagic stroke risk.
captured: 2026-07-09
capture: pdf-read
capture_note: "bmj.com blocks automated fetches with a Cloudflare JS challenge (curl to https://www.bmj.com/content/346/bmj.e8539 and its full.pdf variant both returned HTTP 403 'Just a moment...' pages). Retrieved the identical open-access full text instead via PubMed Central (PMCID PMC3538567, confirmed by NCBI ID-converter against DOI 10.1136/bmj.e8539; oa.fcgi records this article as CC BY-NC) using Europe PMC's PDF render endpoint (https://europepmc.org/articles/PMC3538567?pdf=render). The sibling PDF (rong-2013-egg-chd-stroke-dose-response-meta-analysis.pdf, 13pp) is the authoritative capture; it was converted to plain text with pdftotext -layout and read in full via the Read tool (two passes covering all 13 pages, including both data tables). This markdown file quotes the abstract, the headline results paragraph, the 'what this study adds' box, and the conclusions verbatim (wording and the effect-size figures are load-bearing), gives the full section structure, and summarizes the rest in the capturing agent's own words. Table 2 (per-study relative risks) and the bibliography are not reproduced here -- see the PDF for the full per-cohort detail."
type: ../../lhc/sources/types/epistack-snapshot.md
genre: meta-analysis
tags: [eggs, epidemiology, meta-analysis, open-access]
capture_fidelity: extraction-layer
authoritative_artifact: kb/eggs/sources/rong-2013-egg-chd-stroke-dose-response-meta-analysis.pdf
---

# Egg consumption and CHD/stroke: dose-response meta-analysis (Rong 2013)

Authors: Ying Rong, Li Chen, Tingting Zhu, Yadong Song, Miao Yu, Zhilei Shan, Amanda Sands, Frank B Hu, Liegang Liu
Affiliations: Department of Nutrition and Food Hygiene, Tongji Medical College, Huazhong University of Science and Technology, Wuhan, China; Departments of Nutrition and Epidemiology, Harvard School of Public Health, Boston, MA, USA
Citation: BMJ 2013;346:e8539, doi:10.1136/bmj.e8539, published 7 January 2013
Source (paywalled landing page, Cloudflare-gated for automated fetches): https://www.bmj.com/content/346/bmj.e8539
Open-access mirror used for capture: PubMed Central PMC3538567 (https://pmc.ncbi.nlm.nih.gov/articles/PMC3538567/), retrieved via Europe PMC PDF render
License: Creative Commons Attribution Non-Commercial (CC BY-NC), per the article's own end-of-text license statement and confirmed by PMC's oa.fcgi record
PDF: sibling file `rong-2013-egg-chd-stroke-dose-response-meta-analysis.pdf` (13pp, authoritative verbatim capture)

## Abstract (verbatim)

> **Objective** To investigate and quantify the potential dose-response association between egg consumption and risk of coronary heart disease and stroke.
>
> **Design** Dose-response meta-analysis of prospective cohort studies.
>
> **Data sources** PubMed and Embase prior to June 2012 and references of relevant original papers and review articles.
>
> **Eligibility criteria for selecting studies** Prospective cohort studies with relative risks and 95% confidence intervals of coronary heart disease or stroke for three or more categories of egg consumption.
>
> **Results** Eight articles with 17 reports (nine for coronary heart disease, eight for stroke) were eligible for inclusion in the meta-analysis (3 081 269 person years and 5847 incident cases for coronary heart disease, and 4 148 095 person years and 7579 incident cases for stroke). No evidence of a curve linear association was seen between egg consumption and risk of coronary heart disease or stroke (P=0.67 and P=0.27 for non-linearity, respectively). The summary relative risk of coronary heart disease for an increase of one egg consumed per day was 0.99 (95% confidence interval 0.85 to 1.15; P=0.88 for linear trend) without heterogeneity among studies (P=0.97, I2=0%). For stroke, the combined relative risk for an increase of one egg consumed per day was 0.91 (0.81 to 1.02; P=0.10 for linear trend) without heterogeneity among studies (P=0.46, I2=0%). In a subgroup analysis of diabetic populations, the relative risk of coronary heart disease comparing the highest with the lowest egg consumption was 1.54 (1.14 to 2.09; P=0.01). In addition, people with higher egg consumption had a 25% (0.57 to 0.99; P=0.04) lower risk of developing hemorrhagic stroke.
>
> **Conclusions** Higher consumption of eggs (up to one egg per day) is not associated with increased risk of coronary heart disease or stroke. The increased risk of coronary heart disease among diabetic patients and reduced risk of hemorrhagic stroke associated with higher egg consumption in subgroup analyses warrant further studies.

## Section structure

1. Introduction — cardiovascular disease burden, dietary-cholesterol background (AHA's <300 mg/day recommendation, eggs as a major cholesterol source at ~210 mg/large egg), competing evidence that eggs carry other beneficial nutrients, and the stated rationale for a dose-response meta-analysis given "controversial" prior findings.
2. Methods
   - Search strategy (PubMed/Embase, Jan 1966-June 2012, MOOSE reporting standards)
   - Study selection (prospective design, 3+ egg-intake categories, RR + 95% CI reported)
   - Data extraction (two independent extractors; Newcastle-Ottawa quality scale, 0-9 points)
   - Statistical analysis (per-1-egg/day linear trend via Greenland-Longnecker/Orsini method; restricted cubic splines for non-linearity; Cochran Q / I² heterogeneity; fixed- vs random-effects model selection; Begg/Egger publication-bias tests)
3. Results
   - Literature search (616 PubMed + 824 Embase hits -> 8 articles / 17 reports included)
   - Study characteristics (263,938 participants / 3,081,269 person-years for CHD; 210,404 participants / 4,148,095 person-years for stroke; 3 Asian + 5 US cohorts; all Newcastle-Ottawa "high quality", mean score 7.6)
   - Association between egg consumption and CHD risk (headline null result + diabetic subgroup)
   - Association between egg consumption and stroke risk (headline null result + hemorrhagic/ischemic/diabetic-stroke subgroups)
   - Subgroup analyses (sex, location, cases/participants, follow-up duration, repeated-measurement status, study quality, cholesterol/diet adjustment — all show similar null results)
4. Discussion
   - Summary of principal findings
   - Results in relation to other studies (contrasts with a small Western-Australian-Aborigine study finding elevated risk; cites NHANES III and a Japanese cohort finding inverse stroke associations)
   - Candidate explanations for the null overall association (modest effect of dietary on serum cholesterol; competing beneficial nutrients in eggs; possible confounding by unhealthy lifestyle correlates of egg-eating, which the authors argue would bias toward finding an association, not away from one)
   - Discussion of the diabetic-CHD subgroup finding (proposed mechanism: apolipoprotein E/C-III dysregulation, insulin resistance affecting cholesterol transport)
   - Discussion of the hemorrhagic-stroke inverse finding (candidate mechanism: low serum cholesterol -> arterial-wall necrosis/reduced platelet aggregability)
   - Strengths and limitations (large pooled sample and long follow-up; but self-reported FFQ measurement error, unavailable cooking-method/salt data, uncontrolled egg-size variation, residual confounding by education/other diet, and small subgroup sample sizes)
5. Conclusions (restates the abstract conclusions)
6. "What is already known on this topic" / "What this study adds" boxes (verbatim, see below)
Tables — Table 1 (study characteristics), Table 2 (per-study dietary categories and RRs, partially captured below), Table 3 (subgroup RRs, referenced but not reproduced in this snapshot)
Bibliography — 70 references (not reproduced; see PDF)

## Key findings (verbatim where load-bearing)

**Headline coronary heart disease result:**
> "Six articles with nine reports were included in the dose-response analysis of egg consumption and risk of coronary heart disease. Using a restricted cubic splines model, we found no evidence of a curve linear association between egg consumption and risk of coronary heart disease (P=0.67 for non-linearity...). The summary relative risk of coronary heart disease for an increase of one egg per day was 0.99 (95% confidence interval 0.85 to 1.15; P=0.88 for linear trend). We saw no heterogeneity among studies (P=0.97, I2=0%...). Additionally, Begg and Egger regression tests provided no evidence of substantial publication bias (P>0.05 for both tests)."

**Diabetic-population CHD subgroup (the elevated-risk finding flagged in the task):**
> "Among the included studies, two articles (four total reports) examined the relation between egg consumption and risk of coronary heart disease in populations with diabetes. Owing to the lack of data for person years in diabetic populations, we obtained the summary relative risk comparing the highest with the lowest egg consumption for coronary heart disease in diabetic patients (relative risk 1.54 (1.14 to 2.09); P=0.01...)."

**Headline stroke result:**
> "This dose-response analysis involved six articles with eight reports on egg consumption and stroke risk. We did not find a curve linear association between egg consumption and risk of stroke (P=0.27 for non-linearity...). The combined relative risk of stroke for an increment of one egg consumed per day was 0.91 (95% confidence interval 0.81 to 1.02; P=0.10 for linear trend...). No heterogeneity of effect estimates on relative risks was observed (P=0.46, I2=0%)."

**Stroke-subtype and diabetic-stroke subgroups:**
> "...three articles with four reports provided information on fatal stroke (pooled relative risk 0.94 (0.80 to 1.10); P=0.46...). Moreover, four articles reported results for different types of stroke, and three articles provided results for stroke in those with diabetes. For these studies, the combined relative risks comparing the highest versus lowest egg intake were 0.75 (0.57 to 0.99) for hemorrhagic stroke, 0.91 (0.82 to 1.01) for ischemic stroke, and 0.80 (0.29 to 2.15) for total stroke among people with diabetes."

**"What is already known on this topic" (verbatim box):**
> "Cardiovascular disease affects millions of people in both developed and developing countries. As a major source of dietary cholesterol, eggs have been investigated by several epidemiologic studies in relation to risk of coronary heart disease and stroke. However, whether egg consumption increases the future risk of coronary heart disease and stroke remains unclear."

**"What this study adds" (verbatim box):**
> "Consumption of up to one egg per day was not associated with increased risk of coronary heart disease or stroke. Subgroup analysis suggested that consumption of up to one egg per day was associated with a significantly elevated risk of coronary heart disease in diabetic populations, and a reduced risk of hemorrhagic stroke."

**Discussion's own explicit statement of the study's headline conclusion:**
> "This meta-analysis identified no significant association between egg consumption and risk of coronary heart disease or stroke. Higher intake of eggs (up to one egg per day) was not associated with risk of coronary heart disease or stroke. Similar results were obtained in subgroup analyses. However, among diabetic participants, higher egg consumption was associated with a significantly elevated risk of coronary heart disease. On the other hand, higher egg intake was associated with a lower risk of hemorrhagic stroke. These subgroup results should be interpreted with caution, because only a few studies focused on diabetic participants and particular stroke subtypes."

## Notes on capture

The bmj.com landing page and its `.full.pdf` path both returned Cloudflare "Just a moment..." challenge pages (HTTP 403) to automated fetch — see `capture_note` above for the PMC/Europe-PMC substitution used instead. The sibling PDF was converted with `pdftotext -layout` and the resulting plain text was read in full (13 pages, 2 Read passes, no gaps), including both data tables (Table 1: study characteristics; Table 2: per-study dietary categories and relative risks). Table 3 (subgroup analyses) and the 70-item bibliography were not transcribed into this markdown file — see the PDF for that detail. All content above is either a direct quote (marked) or the capturing agent's own-words summary.
