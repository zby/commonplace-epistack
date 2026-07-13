---
source: https://www.science.org/doi/10.1126/science.abp8715
description: Worobey et al.'s August 2022 Science paper arguing spatial clustering of early COVID-19 cases and positive environmental samples around the Huanan market's live-mammal-vendor section identifies it as the pandemic's epicenter.
captured: 2026-07-09
capture: pdf-read
capture_note: "Sibling PDF (worobey-2022-huanan-market-early-epicenter-covid19.pdf, 17pp, downloaded from the PMC Open Access Subset via the AWS-hosted PMC OA dataset, PMCID PMC9348750) is the authoritative capture. The PDF's text layer is not machine-extractable -- pdftotext (both -layout and raw modes) returns almost no body text, only page-furniture strings (\"First release\", page numbers), apparently a font-encoding issue specific to this Science 'first release' typeset PDF. Body text for this snapshot was instead extracted from the PMC HTML article page (https://pmc.ncbi.nlm.nih.gov/articles/PMC9348750/), which renders the full text server-side and was mechanically stripped of HTML tags before reading (tags stripped, HTML entities decoded, output read via the Read tool in offset chunks -- never the raw HTML). The PDF remains the authoritative artifact for figures, tables, and page-precise citation; the HTML-derived text is the source for all verbatim quotes and section content below. Licensing: Copyright 2022 The Authors, distributed under a Creative Commons Attribution License 4.0 (CC BY) -- open access, exclusive licensee AAAS. Note: this article received a correction (Science 2024 Mar 14;383(6688):eadp1133); the correction itself was not captured or read for this snapshot."
type: ../../lhc/sources/types/epistack-snapshot.md
genre: scientific-paper
tags: [covid, zoonosis]
capture_fidelity: extraction-layer
authoritative_artifact: kb/covid/sources/worobey-2022-huanan-market-early-epicenter-covid19.pdf
---

# The Huanan Seafood Wholesale Market in Wuhan was the early epicenter of the COVID-19 pandemic

Authors: Michael Worobey, Joshua I. Levy, Lorena Malpica Serrano, Alexander Crits-Christoph, Jonathan E. Pekar, Stephen A. Goldstein, Angela L. Rasmussen, Moritz U. G. Kraemer, Chris Newman, Marion P. G. Koopmans, Marc A. Suchard, Joel O. Wertheim, Philippe Lemey, David L. Robertson, Robert F. Garry, Edward C. Holmes, Andrew Rambaut, Kristian G. Andersen
Journal: Science, volume 377, issue 6609, pages 951-959 (first release 26 July 2022)
DOI: 10.1126/science.abp8715
PMCID: PMC9348750; PMID: 35881010
Received 2 March 2022; accepted 18 July 2022.
Source: https://www.science.org/doi/10.1126/science.abp8715
PMC copy (used for text extraction): https://pmc.ncbi.nlm.nih.gov/articles/PMC9348750/
PDF: sibling file `worobey-2022-huanan-market-early-epicenter-covid19.pdf` (17pp, authoritative verbatim capture -- see capture_note on PDF text-layer limitation)

## Abstract (verbatim)

> "Understanding how severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2) emerged in 2019 is critical to preventing zoonotic outbreaks before they become the next pandemic. The Huanan Seafood Wholesale Market in Wuhan, China, was identified as a likely source of cases in early reports but later this conclusion became controversial. We show the earliest known COVID-19 cases from December 2019, including those without reported direct links, were geographically centered on this market. We report that live SARS-CoV-2 susceptible mammals were sold at the market in late 2019 and, within the market, SARS-CoV-2-positive environmental samples were spatially associated with vendors selling live mammals. While there is insufficient evidence to define upstream events, and exact circumstances remain obscure, our analyses indicate that the emergence of SARS-CoV-2 occurred via the live wildlife trade in China, and show that the Huanan market was the epicenter of the COVID-19 pandemic."

## Section structure

1. Introduction / background (WHO notification, initial 41-case cluster, Huanan market exposure history, prior wild-animal-trade hypothesis)
2. Results, with subsections including: "Early cases lived near to and centered on the Huanan market"; "Both early lineages of SARS-CoV-2 were geographically associated with the market"; "Wild animal trading in Wuhan markets"; "Live mammals traded at the Huanan market in November and December 2019"; "Study limitations"
3. Discussion
4. Materials and Methods (in Supplementary Materials)
5. Acknowledgments, author contributions, funding, competing interests, data/materials availability

## The spatial/epidemiological argument (own words, with load-bearing quotes)

The paper's central empirical move is a spatial analysis of the 174 December-2019 COVID-19 cases identified in the 2021 WHO-China mission report (of which the authors could geolocate 155 from the report's maps). Using kernel density estimation, they show the residential locations of these early cases cluster around central Wuhan near the Huanan market -- and, critically, this clustering holds even when restricted to the 120 cases with **no known epidemiological link** to the market:

> "Using all 155 December 2019 cases, the location of the Huanan market lies within the highest density contour that contains 1% of the probability mass... For a KDE estimated using the 120 cases with no known linkage to the market, the market remains within the highest density 1% contour."

They compare this against an empirical null distribution built from Wuhan's age-matched population density, finding all three case categories (all cases, market-linked cases, and market-unlinked cases) were significantly closer to the market than chance would predict (each p<0.001). By contrast, cases from January-February 2020 (once the epidemic had spread widely) show no such market-centered clustering. The paper frames the "unlinked" cases living closer to the market than the "linked" cases as evidence against ascertainment bias explaining the market association: workers' formal market link was defined by *workplace*, while unlinked cases' geographic proximity reflects *residence*, and the residence-based clustering pattern would not be expected if the market association were merely an artifact of contact-tracing from known market workers.

A second empirical strand examines the market's internal layout: SARS-CoV-2-positive environmental samples (collected by Chinese CDC in early 2020) were spatially concentrated in the market's southwest section, which the paper documents (via market-vendor sales records and photographic/video evidence collated in a data supplement) as the section where vendors sold live mammals -- including species such as raccoon dogs (*Nyctereutes procyonoides*), hog badgers (*Arctonyx albogularis*), and red foxes (*Vulpes vulpes*) known to be experimentally susceptible to SARS-related coronaviruses -- in the weeks immediately preceding the outbreak's recognition.

## Discussion's framing of the conclusion (verbatim)

> "Several lines of evidence support the hypothesis that the Huanan market was the epicenter of the COVID-19 pandemic and that SARS-CoV-2 emerged from activities associated with live wildlife trade."

The paper is explicit that it does not have direct animal-sample virological confirmation: "we do not have access to any live animal samples from relevant species." It frames its own contribution as spatial-epidemiological evidence for the market's role, distinguished from -- and cross-referencing -- a companion paper (Pekar et al. 2022, also captured in this collection) for the molecular/genomic evidence of (at least two) separate zoonotic introduction events at the market.

## Study limitations (own words, as stated by the paper itself)

The Results section includes a dedicated "Study limitations" subsection (not fully read in detail for this snapshot -- see PDF/PMC page for its complete text); the Discussion additionally acknowledges that exact upstream circumstances (which animal, which specific transmission event) remain unidentified, and that the analysis is necessarily geographic/statistical rather than a direct virological chain of custody from a specific animal to a specific human case.

## Notes on capture

The sibling PDF's text layer did not extract via `pdftotext` (neither `-layout` nor raw mode) -- this appears to be a font-encoding artifact of this specific Science "first release" PDF, not a tool failure (confirmed: `pdftotext` produced only page-furniture text, no body content, across multiple invocation modes). Per this collection's capture procedure ("extract mechanically before reading" using whatever mechanical method actually works), the PMC HTML rendering of the same article was fetched and stripped of markup with a Python script (regex tag-stripping plus `html.unescape` for entities), then read in offset-limited chunks via the Read tool -- never the raw HTML or raw PDF bytes. The Results section's full internal structure (spatial statistics figures, the wild-animal-trade species table, market stall-level sample data) and the Materials and Methods / Supplementary Materials were not read in detail; only the Abstract, Introduction, the two headline Results subsections on spatial clustering, and the Discussion were read closely. Figures and their captions were not transcribed.
