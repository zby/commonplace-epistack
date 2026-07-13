---
source: https://health.gov/sites/default/files/2019-09/2015-2020_Dietary_Guidelines.pdf
description: "The 2015-2020 Dietary Guidelines' final policy text on dietary cholesterol: drops the numeric 300 mg/day cap from its quantitative Key Recommendations but retains qualitative caution ('as little as possible')."
captured: 2026-07-09
capture: pdf-read
capture_note: "Verbatim capture split across two files: the sibling PDF (dietary-guidelines-for-americans-2015-2020.pdf, 144pp) is the authoritative capture. It was not read page-by-page via the Read tool; per kb/instructions/capture-long-documents.md it was extracted mechanically with `pdftotext -layout` to a scratch text file, then that extraction was grepped for every 'cholesterol' occurrence (~35 hits) and 'egg' occurrence, and the surrounding text of each was read to locate the load-bearing passages. This markdown file quotes verbatim only the handful of short sentences that carry the case's central claim (the 300 mg/day cap's removal and its replacement qualitative guidance), reproduces the document's Key-Recommendations quantitative-limits list (short, load-bearing), and gives an own-words summary of the rest of the relevant chapter and of the document's overall structure. The bulk of the document -- Chapter 2 (food-group shift guidance), Chapter 3 (implementation/settings), all 14 appendixes (food-pattern tables, calorie tables, glossary, food-safety guidance, nutrient-source tables), and most of the Executive Summary and Introduction narrative -- was not read in full; it is out of scope for this ingest, which targets the document's treatment of dietary cholesterol and, secondarily, of eggs specifically. For the full document, read the PDF or the full extracted text (not committed to the KB)."
type: ../../lhc/sources/types/epistack-snapshot.md
genre: guideline-report
tags: [eggs, guidelines, guideline-report, government-report, policy]
capture_fidelity: partial-extraction
authoritative_artifact: kb/eggs/sources/dietary-guidelines-for-americans-2015-2020.pdf
---

# 2015-2020 Dietary Guidelines for Americans (final policy document)

Authors/Publisher: U.S. Department of Health and Human Services (HHS) and U.S. Department of Agriculture (USDA), Office of Disease Prevention and Health Promotion (ODPHP)
Full title: "2015-2020 Dietary Guidelines for Americans," 8th Edition
Published: December 2015 (PDF metadata creation date March 2016; this is the binding federal policy document, distinct from and downstream of the DGAC's February 2015 advisory-committee evidence report, captured separately in this collection as `dgac-2015-scientific-report.md`)
Source (this capture): https://health.gov/sites/default/files/2019-09/2015-2020_Dietary_Guidelines.pdf
PDF: sibling file `dietary-guidelines-for-americans-2015-2020.pdf` (144pp, authoritative verbatim capture)

## Document structure (own-words, from the front-matter table of contents)

- Executive Summary (p. x) -- the five overarching Guidelines and headline framing; no quantitative or qualitative dietary-cholesterol guidance appears here (checked: the only "cholesterol" hits in the Introduction/Executive-Summary portion of the extracted text are background epidemiological facts about *blood* cholesterol prevalence in a health-conditions table, not dietary guidance)
- Chapter 1. Key Elements of Healthy Eating Patterns (p. 13) -- **contains both the quantitative Key Recommendations list (p. 14) and the narrative Dietary Cholesterol discussion (pp. 31-33) that this ingest targets**
- Chapter 2. Shifts Needed To Align With Healthy Eating Patterns (p. 37) -- food-group-level shift guidance, not read in full
- Chapter 3. Everyone Has a Role in Supporting Healthy Eating Patterns (p. 63) -- implementation/settings guidance, not read in full
- Appendixes 1-14 (pp. 73-119+) -- calorie/food-pattern tables, glossary, nutrient-source tables, food-safety guidance; not read in full

## The quantitative Key Recommendations (verbatim list) -- cholesterol is absent

Chapter 1's headline "Key Recommendations: Components of Healthy Eating Patterns" (p. 14) lists which diet components carry a specified numeric limit. Dietary cholesterol is not among them:

> "Key Recommendations that are quantitative are provided for several components of the diet that should be limited... Consume less than 10 percent of calories per day from added sugars[3] / Consume less than 10 percent of calories per day from saturated fats[4] / Consume less than 2,300 milligrams (mg) per day of sodium[5] / If alcohol is consumed, it should be consumed in moderation..."

No cholesterol line appears in this list. This mirrors, in the final policy text, the same structural fact the DGAC's own report showed in its Executive Summary: the cholesterol question does not surface in the document's headline recommendation set.

## The Dietary Cholesterol passage (verbatim key sentences) -- Chapter 1, pp. 31-33

Later in the same chapter, under a subsection titled "Dietary Cholesterol," the document explains the removal and states what replaces it:

> "The Key Recommendation from the 2010 Dietary Guidelines to limit consumption of dietary cholesterol to 300 mg per day is not included in the 2015 edition, but this change does not suggest that dietary cholesterol is no longer important to consider when building healthy eating patterns. As recommended by the IOM, individuals should eat as little dietary cholesterol as possible while consuming a healthy eating pattern."

And, a few sentences later, the document gives its own reason for not replacing the dropped number with a different number:

> "Adequate evidence is not available for a quantitative limit for dietary cholesterol specific to the Dietary Guidelines."

The passage continues (own-words summary, not verbatim): dietary cholesterol occurs only in animal foods (egg yolk, dairy, shellfish, meats, poultry); egg yolks and some shellfish are singled out as foods that are higher in dietary cholesterol without being correspondingly higher in saturated fat; the USDA Food Patterns (the document's own worked example diets) are described as incidentally low in dietary cholesterol (about 100-300 mg across the 12 calorie levels) as a side effect of being low in saturated fat, not as a target in themselves; current average U.S. intake is stated as approximately 270 mg/day. The passage also asserts (own-words paraphrase) that eating patterns with lower dietary-cholesterol intake are linked to reduced CVD risk in "strong" cohort-study and trial evidence, and to reduced obesity risk in "moderate" evidence -- without isolating dietary cholesterol as an independent causal factor from the overall eating pattern (the document explicitly frames health relationships as attaching to whole eating patterns, "not necessarily to an isolated aspect of the diet").

## Eggs specifically (own-words summary)

Eggs are treated throughout the document as a recommended member of the "Meats, Poultry, Eggs" protein-foods subgroup, not as a food to limit: they appear in the healthy-eating-pattern component list (p. 14), in food-pattern intake tables (e.g. Appendix 3's worked example, not read in full here), and in one positive-nutrient-framing mention (own-words: eggs are named as the leading dietary source of choline among protein foods, in a passage on nutrient adequacy). The document does not single out eggs for a cautionary statement distinct from the general dietary-cholesterol guidance above.

## Notes on capture

The 144-page PDF was not read via the Read tool in full; per `kb/instructions/capture-long-documents.md`, it was extracted mechanically first with `pdftotext -layout`, then the extracted text was searched for "cholesterol" (~35 matches) and "egg" (~35 matches), and the surrounding context of each was read in the extraction to locate the load-bearing passages reproduced above and confirm no other passage adds a materially distinct cholesterol conclusion. This markdown file quotes verbatim only the shortest sentences carrying the case's central claim (the 300 mg/day cap's removal and its qualitative replacement) and paraphrases the surrounding context and the rest of the document's structure in the author agent's own words. For any other passage, read the PDF.
