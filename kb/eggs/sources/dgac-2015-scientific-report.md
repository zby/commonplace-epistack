---
source: https://odphp.health.gov/sites/default/files/2019-09/Scientific-Report-of-the-2015-Dietary-Guidelines-Advisory-Committee.pdf
description: The 2015 DGAC's evidence report; source of "cholesterol is not a nutrient of concern for overconsumption," reversing the prior 300 mg/day cap, buried in Part D Ch.1 not the Executive Summary.
captured: 2026-07-09
capture: pdf-read
capture_note: "Verbatim capture split across two files: the sibling PDF (dgac-2015-scientific-report.pdf, 436pp) is the authoritative capture. It was not read page-by-page via the Read tool (436pp exceeds sensible context use per kb/instructions/capture-long-documents.md); instead it was extracted mechanically with `pdftotext -layout` to a scratch text file, then the extracted text was grepped for every 'cholesterol' occurrence (84 hits) and the surrounding text around each was read to locate and verify the load-bearing passage. This markdown file quotes verbatim the single passage that matters for this case (Part D, Chapter 1, Question 2's cholesterol conclusion, report pp.57-58 / PDF page ~71) plus its immediate before/after context (the saturated fat conclusion that precedes it and the question framing), gives the report's own table-of-contents structure, and gives an own-words summary of where else 'cholesterol' appears (all biomarker-table/appendix references, not additional conclusions). The Executive Summary (report pp.1-7) and the remaining ~350 pages covering other topics (sodium, added sugars, dietary patterns, physical activity, sustainability, etc.) were not read in full; they are out of scope for this ingest, which targets only the cholesterol conclusion and its context. For the full report, read the PDF or the full extracted text (not committed to the KB)."
type: ../../lhc/sources/types/epistack-snapshot.md
genre: advisory-committee-report
tags: [eggs, guidelines, guideline-report, government-report]
capture_fidelity: partial-extraction
authoritative_artifact: kb/eggs/sources/dgac-2015-scientific-report.pdf
---

# Scientific Report of the 2015 Dietary Guidelines Advisory Committee

Authors: 2015 Dietary Guidelines Advisory Committee (a federal advisory committee of appointed nutrition scientists), with support from USDA's Agricultural Research Service Nutrition Evidence Library
Publisher: U.S. Department of Agriculture (USDA) and U.S. Department of Health and Human Services (HHS)
Full title: "Scientific Report of the 2015 Dietary Guidelines Advisory Committee: Advisory Report to the Secretary of Health and Human Services and the Secretary of Agriculture"
Published: February 2015 (submitted to the Secretaries January 2015; PDF title page shows both "January 2015" and "February 2015" -- see capture note below)
Source (this capture): https://odphp.health.gov/sites/default/files/2019-09/Scientific-Report-of-the-2015-Dietary-Guidelines-Advisory-Committee.pdf (odphp.health.gov mirror; the canonical dietaryguidelines.gov and ods.od.nih.gov mirrors returned HTTP 403 to automated fetch at capture time, see Limitations in the sibling ingest report)
PDF: sibling file `dgac-2015-scientific-report.pdf` (436pp, authoritative verbatim capture)

## Title-page date note (capture artifact, not analysis)

The PDF's rendered title page overlays two title blocks, one reading "January 2015" and one reading "February 2015" (a layout/OCR artifact from the source PDF itself, not a mis-scan by this capture). The report's own suggested citation (front matter) gives the year as 2015 without a specific month; secondary sources (e.g. PubMed indexing) generally cite February 2015. This snapshot reproduces the ambiguity rather than picking one date, since it is present in the source PDF as captured.

## Key passage (verbatim) -- the cholesterol conclusion

From Part D, Chapter 1: Food and Nutrient Intakes, and Health: Current Status and Trends, **Question 2: "Of the nutrients that are underconsumed or overconsumed, including over the Tolerable Upper Limit of Intake (UL), which present a substantial public health concern?"** (report pp. 57-58; the "Nutrients of concern for overconsumption" answer, which also covers sodium and saturated fat before reaching cholesterol):

> "Saturated fat is still a nutrient of concern for overconsumption, particularly for those older than the age of 50 years.
>
> Cholesterol—Previously, the Dietary Guidelines for Americans recommended that cholesterol intake be limited to no more than 300 milligrams per day. The 2015 DGAC will not bring forward this recommendation because available evidence shows no appreciable relationship between consumption of dietary cholesterol and serum cholesterol, consistent with the conclusions of the AHA/ACC report.2, 35 **Cholesterol is not a nutrient of concern for overconsumption.**"

(Superscript citation markers "2, 35" refer to the report's own bibliography, not reproduced in this snapshot; "2" is elsewhere identified in-text as the 2013 AHA/American College of Cardiology (AHA/ACC) lifestyle-management report on CVD risk reduction, which the DGAC also relied on for its saturated-fat conclusion.)

## Where this sits in the report

This conclusion is **not** restated in the report's Executive Summary (Part A, report pp. 1-7); the Executive Summary's discussion of overconsumed nutrients emphasizes sodium and saturated fat and does not headline the cholesterol reversal (checked: no "cholesterol" or "nutrient of concern" hits in the Executive Summary section of this capture's extracted text). The cholesterol conclusion appears only in the Part D, Chapter 1 evidence-review answer to Question 2, i.e. inside the report's science-base chapters, not its top-level summary.

All other "cholesterol" occurrences in the report (84 total hits in the extracted text) are either: (a) biomarker table/appendix references (total cholesterol, HDL-C, LDL-C, triglycerides as measured health-status indicators, unrelated to the dietary-intake conclusion above), or (b) bibliography citations to the Institute of Medicine's Dietary Reference Intakes report title, which includes the word "Cholesterol" in its title. None of these add to or qualify the Question 2 conclusion quoted above.

## Table of contents (own-words structure, from the report's own front-matter TOC)

- Part A. Executive Summary (p.1)
- Part B. Setting the Stage and Integrating the Evidence (p.8) — Ch.1 Introduction; Ch.2 2015 DGAC Themes and Recommendations
- Part C. Methodology (p.30) — systematic review process, NEL (Nutrition Evidence Library) methodology
- Part D. Science Base (p.47) — the report's evidentiary core:
  - Ch.1 Food and Nutrient Intakes, and Health: Current Status and Trends (p.47) — **contains Question 2 and the cholesterol conclusion, at pp.57-58**
  - Ch.2 Dietary Patterns, Foods and Nutrients, and Health Outcomes (p.183)
  - Ch.3 Individual Diet and Physical Activity Behavior Change (p.234)
  - Ch.4 Food Environment and Settings (p.264)
  - Ch.5 Food Sustainability and Safety (p.283)
  - Ch.6 Cross-Cutting Topics of Public Health Importance (p.331) — includes a dedicated saturated-fat working-group discussion (cross-referenced by the Question 2 saturated-fat conclusion)
  - Ch.7 Physical Activity (p.358)
- Part E. Appendices (p.372) — includes Appendix E-2 supplementary documentation and Appendix E-3 USDA Food Patterns modeling, both cross-referenced by the Question 2 answer for further detail

## Notes on capture

The 436-page PDF was not read via the Read tool in full; per `kb/instructions/capture-long-documents.md`, it was extracted mechanically first with `pdftotext -layout`, then the extracted text was searched for "cholesterol" (84 matches) and the surrounding context of each was read in the extraction to locate the load-bearing Question 2 passage and confirm no other passage adds a distinct conclusion. This markdown file reproduces that one passage verbatim (with its immediate saturated-fat lead-in, since both conclusions share the same "Nutrients of concern for overconsumption" answer block) and summarizes the rest of the report's structure in the author agent's own words from the table of contents. For any other passage, read the PDF.
