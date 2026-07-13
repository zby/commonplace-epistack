---
source: https://www.science.org/doi/10.1126/science.abp8337
description: Pekar et al.'s August 2022 Science paper arguing SARS-CoV-2's early genomic diversity (lineages A and B) resulted from at least two separate zoonotic transmission events around mid-to-late November 2019.
captured: 2026-07-09
capture: pdf-read
capture_note: "Sibling PDF (pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.pdf, 14pp, downloaded from the PMC Open Access Subset via the AWS-hosted PMC OA dataset, PMCID PMC9348752) is the authoritative capture. As with the companion Worobey et al. 2022 capture in this collection, the PDF's text layer is not machine-extractable via pdftotext (font-encoding issue specific to this Science 'first release' typeset PDF; pdftotext returned only page-furniture text and a stray results table, no body prose). Body text for this snapshot was instead extracted from the PMC HTML article page (https://pmc.ncbi.nlm.nih.gov/articles/PMC9348752/), mechanically stripped of HTML tags and with entities decoded before reading -- never the raw HTML. The PDF remains the authoritative artifact for figures, tables, and page-precise citation. Licensing: Copyright 2022 The Authors, distributed under a Creative Commons Attribution License 4.0 (CC BY) -- open access, exclusive licensee AAAS. Note: this article received a correction/erratum (Science 2023 Oct 13;382(6667):eadl0585); the correction itself was not captured or read for this snapshot."
type: ../../lhc/sources/types/epistack-snapshot.md
genre: scientific-paper
tags: [covid, zoonosis]
capture_fidelity: extraction-layer
authoritative_artifact: kb/covid/sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.pdf
---

# The molecular epidemiology of multiple zoonotic origins of SARS-CoV-2

Authors: Jonathan E. Pekar, Andrew Magee, Edyth Parker, Niema Moshiri, Katherine Izhikevich, Jennifer L. Havens, Karthik Gangavarapu, Lorena M. Malpica Serrano, Alexander Crits-Christoph, Nathaniel L. Matteson, Mark Zeller, Joshua I. Levy, Jade C. Wang, Scott Hughes, Jungmin Lee, Heedo Park, Man-Seong Park, Katherine Ching Zi Yan, Raymond T. P. Lin, Mohd Noor Mat Isa, Yusuf Mohamed Noor, Tetyana I. Vasylyeva, Robert F. Garry, Edward C. Holmes, Andrew Rambaut, Marc A. Suchard, Kristian G. Andersen, Michael Worobey, Joel O. Wertheim
Journal: Science, volume 377, issue 6609, pages 960-966 (first release 26 July 2022)
DOI: 10.1126/science.abp8337
PMCID: PMC9348752; PMID: 35881005
Source: https://www.science.org/doi/10.1126/science.abp8337
PMC copy (used for text extraction): https://pmc.ncbi.nlm.nih.gov/articles/PMC9348752/
PDF: sibling file `pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.pdf` (14pp, authoritative verbatim capture -- see capture_note on PDF text-layer limitation)

## Abstract (verbatim)

> "Understanding the circumstances that lead to pandemics is important for their prevention. Here, we analyze the genomic diversity of severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2) early in the coronavirus disease 2019 (COVID-19) pandemic. We show that SARS-CoV-2 genomic diversity before February 2020 likely comprised only two distinct viral lineages, denoted A and B. Phylodynamic rooting methods, coupled with epidemic simulations, reveal that these lineages were the result of at least two separate cross-species transmission events into humans. The first zoonotic transmission likely involved lineage B viruses around 18 November 2019 (23 October-8 December), while the separate introduction of lineage A likely occurred within weeks of this event. These findings indicate that it is unlikely that SARS-CoV-2 circulated widely in humans prior to November 2019 and define the narrow window between when SARS-CoV-2 first jumped into humans and when the first cases of COVID-19 were reported. As with other coronaviruses, SARS-CoV-2 emergence likely resulted from multiple zoonotic events."

## Section structure

1. Introduction / background (lineage A/B nomenclature, earliest sampled genomes -- lineage B: Wuhan/IPBCAMS-WH-01/2019 and reference genome Hu-1, both linked to the Huanan market; lineage A: Wuhan/IME-WH01/2019 and Wuhan/WH04/2020)
2. Results, with subsections including: "Erroneous assignment of haplotypes intermediate to lineages A and B"; "Progenitor genome reconstruction"; "Reversions across the early pandemic phylogeny"; "Inferring the MRCA of SARS-CoV-2" (with a posterior-probability table over candidate ancestral haplotypes); "Separate introductions of lineages A and B"; "Timing the introductions of lineages A and B"; "Minimal cryptic circulation of SARS-CoV-2 / Additional introductions"; "Limitations"
3. Discussion
4. Materials and Methods (in Supplementary Materials)
5. Acknowledgments, author contributions, funding, competing interests, data/materials availability

## The two-introductions / molecular-clock argument (own words, with load-bearing quotes)

The paper opens from a stated paradox: lineage A sits genetically closer to bat sarbecoviruses (differing from lineage B by two nucleotide substitutions, C8782T and T28144C, that are shared with related bat coronaviruses), which would suggest lineage A is ancestral -- yet lineage B is the lineage that actually predominated in the earliest sampled human cases, especially those linked to the Huanan market (all eleven lineage-B genomes sequenced from market-linked cases, including the earliest sampled genome and the reference genome Hu-1). The paper states this directly:

> "The genomic diversity of SARS-CoV-2 during the early pandemic presents a paradox. Lineage A viruses are at least two mutations closer to bat coronaviruses, indicating that the ancestor of SARS-CoV-2 arose from this lineage. However, lineage B viruses predominated early in the pandemic, particularly at the Huanan market, indicating that this lineage began spreading earlier in humans. Further complicating this matter is the molecular clock of SARS-CoV-2 in humans, which rejects a single-introduction origin of the pandemic from a lineage A virus."

Their resolution -- the paper's central claim -- is that this is not actually a paradox once at least two independent zoonotic introductions are allowed for: one of lineage B progenitor viruses (dated, via phylodynamic rooting methods combined with epidemic simulation, to around 18 November 2019, with a 95% interval of 23 October-8 December 2019) and a separate introduction of lineage A progenitor viruses within weeks afterward, in late November 2019. The paper reports that a companion analysis (Worobey et al. 2022, also captured in this collection) found the two earliest lineage-A cases to be geographically closer to the Huanan market than expected by chance despite having no documented link to it -- offered as independent, non-genomic corroboration of a market-associated origin for lineage A as well as lineage B. The paper also notes a subsequently reported positive environmental sample (attributed to "Gao et al.") confirming lineage A's presence at the market via discarded gloves.

A secondary strand of the argument concerns cryptic circulation: using the high real-world extinction rate of SARS-CoV-2 transmission chains (chains that die out without onward spread), the authors argue against the alternative "single silent-spread" hypothesis -- that SARS-CoV-2 could have circulated undetected in humans for a long period before the officially recognized outbreak, only later diversifying into lineages A and B by mutation within humans. The paper's Results describe simulating epidemic trajectories under both hypotheses and evaluating which is more consistent with the observed lineage-diversity pattern and the narrow window between an inferred jump and the first detected cases.

## Discussion's own framing of the pathway (verbatim)

> "The most probable explanation for the introduction of SARS-CoV-2 into humans involves zoonotic jumps from as-yet undetermined, intermediate host animals at the Huanan market."

The paper is explicit that it treats a two-introduction, market-associated zoonotic origin as best supported by the combined genomic and epidemiological evidence, while noting it cannot rule out additional, undetected ("cryptic") introductions whose transmission chains went extinct without leaving genomic traces: "the two zoonotic events establishing lineages A and B may have been accompanied by additional, cryptic introductions... such introductions could easily be missed."

## Limitations (own words, as stated by the paper itself)

The Results section includes a dedicated "Limitations" subsection (not read in full detail for this snapshot -- see PDF/PMC page for complete text). The Discussion separately acknowledges that the putative animal reservoir's genomic diversity at the Huanan market was likely shallower than that documented for the SARS-CoV-1 and MERS-CoV animal reservoirs, which the paper states makes the multiple-introduction signature harder to detect by the same methods that worked for those prior outbreaks, and that the analysis cannot identify the specific intermediate host species.

## Notes on capture

As with the companion Worobey et al. 2022 capture, `pdftotext` (both `-layout` and raw mode) failed to extract usable body text from the sibling PDF -- output was limited to page-furniture strings and one incidentally-extractable results table (Table 1, posterior probabilities of the inferred ancestral haplotype), confirming a font-encoding issue specific to this Science "first release" PDF rather than a one-off failure. The PMC HTML article page was fetched and mechanically stripped of markup (regex tag-stripping, `html.unescape` for entities) to produce the text this snapshot draws from; it was read in offset-limited chunks via the Read tool, never in one pass. The full statistical/phylodynamic methodology (Bayesian rooting methods, epidemic-simulation parameters, the complete posterior-probability table across all candidate ancestral haplotypes) and the Materials and Methods / Supplementary Materials were not read in detail; only the Abstract, Introduction/background, the Results subsections most directly bearing on the two-introductions claim and its dating, and the Discussion were read closely. Figures and their captions were not transcribed.
