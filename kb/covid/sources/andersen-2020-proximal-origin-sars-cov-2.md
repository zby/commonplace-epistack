---
source: https://www.nature.com/articles/s41591-020-0820-9
description: Andersen, Rambaut, Lipkin, Holmes & Garry's influential March 2020 Nature Medicine correspondence arguing SARS-CoV-2's genomic features are consistent with natural origin, not laboratory engineering.
captured: 2026-07-09
capture: pdf-read
capture_note: "Sibling PDF (andersen-2020-proximal-origin-sars-cov-2.pdf, 3pp, downloaded from the PMC Open Access Subset, PMCID PMC7095063) is the authoritative capture. The article is short (a 3-page correspondence piece, not a full research article with an Abstract section) and its pdftotext -layout extraction was clean and complete, so the full mechanical-extraction text was read for this snapshot -- no pages were skipped. Per this collection's capture procedure, the markdown snapshot below still uses only short, load-bearing verbatim quotes rather than reproducing the full text; the rest is own-words summary. Licensing: copyright Springer Nature America, Inc. 2020; made available via the PMC Open Access Subset for unrestricted research re-use for the duration of the WHO COVID-19 pandemic declaration (not a standing CC BY license) -- see PMC copyright notice on the article page."
type: ../../lhc/sources/types/epistack-snapshot.md
genre: scientific-paper
tags: [covid, zoonosis]
capture_fidelity: extraction-layer
authoritative_artifact: kb/covid/sources/andersen-2020-proximal-origin-sars-cov-2.pdf
---

# The proximal origin of SARS-CoV-2

Authors: Kristian G. Andersen (Scripps Research), Andrew Rambaut (University of Edinburgh), W. Ian Lipkin (Columbia University), Edward C. Holmes (University of Sydney), Robert F. Garry (Tulane University / Zalgen Labs)
Journal: Nature Medicine, volume 26, issue 4, pages 450-452 (published online 17 March 2020)
DOI: 10.1038/s41591-020-0820-9
PMCID: PMC7095063; PMID: 32284615
Source: https://www.nature.com/articles/s41591-020-0820-9
PMC copy: https://pmc.ncbi.nlm.nih.gov/articles/PMC7095063/
PDF: sibling file `andersen-2020-proximal-origin-sars-cov-2.pdf` (3pp, authoritative verbatim capture; full text read for this snapshot -- see capture_note)

## Article type and structure

This is a "correspondence" (editorial-style scientific letter), not a full research article -- it has no formal Abstract, Methods, or Results sections. Its structure:

1. Opening framing: purpose is to review what can be deduced about SARS-CoV-2's origin from comparative genomic analysis.
2. "Notable features of the SARS-CoV-2 genome" -- two subsections: (1) mutations in the receptor-binding domain (RBD); (2) the polybasic furin cleavage site and O-linked glycans.
3. "Theories of SARS-CoV-2 origins" -- three subsections, each a candidate scenario: (1) natural selection in an animal host before zoonotic transfer; (2) natural selection in humans following zoonotic transfer; (3) selection during passage (i.e., an inadvertent laboratory-culture origin).
4. "Conclusions."

## Headline claim (verbatim)

> "Our analyses clearly show that SARS-CoV-2 is not a laboratory construct or a purposefully manipulated virus."

## The two genomic features the argument rests on (own words)

The authors identify two notable genomic features of SARS-CoV-2 relative to other beta-coronaviruses: (1) the receptor-binding domain (RBD) of the spike protein appears optimized for binding human ACE2, but via a solution structurally different from what computational models had predicted would be optimal -- which the authors read as evidence of natural selection rather than deliberate design, since a designer would likely have used a previously known optimal binding solution; and (2) a polybasic (furin) cleavage site at the S1-S2 junction of the spike protein, absent from SARS-CoV-2's closest known relatives, which they argue can plausibly arise through known natural evolutionary mechanisms (recombination, insertion/deletion mutation) and has analogues in other virus families (e.g., avian influenza hemagglutinin).

## The two-scenario framing (verbatim)

> "the genetic data irrefutably show that SARS-CoV-2 is not derived from any previously used virus backbone. Instead, we propose two scenarios that can plausibly explain the origin of SARS-CoV-2: (i) natural selection in an animal host before zoonotic transfer; and (ii) natural selection in humans following zoonotic transfer. We also discuss whether selection during passage could have given rise to SARS-CoV-2."

Own-words summary of each:

1. **Natural selection in an animal host before zoonotic transfer.** A progenitor virus in an animal host (the paper discusses bats as the likely reservoir and notes Malayan pangolin coronaviruses share a highly similar RBD) could have acquired the RBD-optimizing mutations before jumping to humans; the polybasic cleavage site would then need to have arisen either in that animal host or, per the paper's own reasoning about undersampled animal-virus diversity, possibly during early human-to-human transmission.
2. **Natural selection in humans following zoonotic transfer.** A progenitor virus without the human-optimized RBD or the polybasic cleavage site could have jumped to humans and then acquired both features through undetected human-to-human transmission before the outbreak was large enough to trigger surveillance -- a scenario the paper compares structurally to MERS-CoV's repeated camel-to-human spillovers.
3. **Selection during passage (laboratory-culture scenario).** The paper considers, then argues against, an inadvertent-laboratory-origin scenario involving passage of a bat SARS-CoV-like virus in cell culture or animal models: it states this would require a progenitor virus of very high genetic similarity to SARS-CoV-2 that "has not been described," and that the joint acquisition of both the polybasic cleavage site and the predicted O-linked glycans is "unlikely to have occurred due to cell-culture passage" since such features suggest involvement of an immune system.

## Conclusion's own hedging (verbatim)

> "Although the evidence shows that SARS-CoV-2 is not a purposefully manipulated virus, it is currently impossible to prove or disprove the other theories of its origin described here. However, since we observed all notable SARS-CoV-2 features, including the optimized RBD and polybasic cleavage site, in related coronaviruses in nature, we do not believe that any type of laboratory-based scenario is plausible."

## Competing interests (as declared in the paper)

The paper's own competing-interests statement: "R.F.G. is co-founder of Zalgen Labs, a biotechnology company that develops countermeasures to emerging viruses." No other competing interests are declared by the other four authors.

## Notes on capture

Mechanical extraction via `pdftotext -layout` on the sibling PDF produced a complete, clean 218-line text (this is a 3-page article, not a long document requiring partial reads); the full extracted text was read. The markdown above nonetheless follows this collection's short-verbatim-quote convention rather than reproducing the full article text -- own-words paraphrase covers everything not directly quoted. Figure 1 (the sequence-alignment figure showing RBD contact-residue mutations and the polybasic cleavage site / O-linked glycan region) was not transcribed; see the PDF for the figure and its full caption.
