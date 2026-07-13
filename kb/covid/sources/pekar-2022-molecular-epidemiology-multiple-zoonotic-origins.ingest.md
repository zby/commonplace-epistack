---
description: "Ingest of Pekar et al. 2022 Science: molecular-clock and phylodynamic analysis argues SARS-CoV-2's lineage A/B diversity arose from at least two separate zoonotic introductions around November 2019."
source_snapshot: "kb/covid/sources/pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md"
ingested: "2026-07-09"
type: ../../lhc/sources/types/epistack-ingest-report.md
domains: [covid-origins, zoonotic-hypothesis, molecular-clock, phylodynamics]
standing:
  evidential_role: primary-evidence
  review_process: peer-reviewed research article (Science); received an erratum (2023-10-13) that is not captured or read here
  mandate: none — academic research team
  evidentiary_access: published early-pandemic genomic sequences; no direct sampling of an intermediate host. The paper's inference assumes the released early-sequence record is representative — an assumption complicated by Chinese control over what was released, which the paper's own text does not address as a limit on its inference
  disclosed_interests: not-captured — ICMJE disclosures likely present in Science but not recorded in this ingest
  uncertainty_convention: statistical confidence intervals and simulation-based inference; date estimates depend on the chosen phylodynamic rooting and simulation methods
  independence: not independent of worobey-2022 (coordinated two-paper Science package, cross-referencing, overlapping authors) or of andersen-2020 (Garry, Holmes, Rambaut, Andersen on all three)
---

# Ingest: The molecular epidemiology of multiple zoonotic origins of SARS-CoV-2

Source: pekar-2022-molecular-epidemiology-multiple-zoonotic-origins.md
Captured: 2026-07-09
From: https://www.science.org/doi/10.1126/science.abp8337

## Classification

Genre: scientific-paper -- nearest enum fit, but a coarse one. This is a full peer-reviewed research article with original phylodynamic/statistical methodology, and (as with the two companion ingests in this task) the shipped `source_type` enum has no distinction for "original research article" versus "letter/correspondence" or "meta-analysis/systematic review" -- flagging per this ingest task's instruction; this is a known, already-logged backlog item (see `backlog-to-commonplace.md`, eggs-case entry on the same gap), not a new one.
Domains: covid-origins, zoonotic-hypothesis, molecular-clock, phylodynamics
Author: Jonathan E. Pekar (UC San Diego) as lead author with a 26-author team spanning phylodynamics, virology, and epidemiology across multiple institutions, including substantial overlap with the companion Worobey et al. 2022 paper's author list (Garry, Holmes, Rambaut, Andersen, Suchard, Worobey, Wertheim among others appear on both papers) and with the 2020 Andersen et al. "Proximal Origin" paper (Andersen, Rambaut, Holmes, Garry). Published in Science, open access under CC BY 4.0; received an erratum (Science 2023 Oct 13, not captured/read here). As with the companion Worobey paper, the shared-authorship pattern across all three papers in this ingest task is a relevant independence signal, not three arm's-length research groups.

## Summary

Pekar et al. use phylodynamic rooting methods combined with epidemic simulation to argue that SARS-CoV-2's earliest documented genomic diversity -- confined to two lineages, A and B -- is best explained by at least two separate zoonotic transmission events into humans rather than a single introduction followed by in-human diversification. The paper resolves an apparent paradox (lineage A is genetically closer to bat sarbecoviruses, suggesting ancestral status, yet lineage B predominated in the earliest sampled human cases, especially those linked to the Huanan market) by dating a lineage B introduction to around 18 November 2019 and a separate lineage A introduction within weeks afterward, both estimated as most likely tied to the Huanan market. It further argues, via simulation of transmission-chain extinction rates, against a single-introduction-plus-long-cryptic-circulation alternative explanation for the observed diversity pattern. The paper explicitly frames itself as a molecular/genomic complement to the companion Worobey et al. 2022 spatial-epidemiological paper, cross-referencing it directly for corroborating (non-genomic) evidence that the earliest lineage A cases were also geographically close to the market.

## Connections Found

Pekar 2022 is the molecular-clock half of a coordinated two-paper Science package with Worobey 2022; the papers cross-reference each other and share much of their author list, so the casebook represents them as a coordinated pair rather than as two independent lines of evidence. Its specific contribution to the map is a *dated* two-introduction model (lineages A and B, November 2019) that sharpens Andersen 2020's general "natural selection in an animal host or in early humans" framing into a testable timeline — and thereby also sharpens what the lab-leak side would have to displace.

An earlier version of this ingest speculated that this paper bears on the Bloom letter's dating arguments, hedged with "if that source discusses timing" — it does not; the letter takes no position on molecular-clock dating. That edge is withdrawn as speculative.

- [Whether the Huanan market was the pandemic's epicenter or an amplifier](../notes/huanan-market-epicenter-contested-joint.md) — evidence: the two-introduction molecular-clock dating that constrains when and how often the virus entered humans
- [Whether SARS-CoV-2 arose from zoonotic spillover or a laboratory-associated incident](../notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md) — evidence: the zoonotic pole's phylodynamic argument
- [worobey-2022-huanan-market-early-epicenter-covid19.md](./worobey-2022-huanan-market-early-epicenter-covid19.md) — compares-with: the spatial-epidemiological half of the same coordinated package, with a substantially overlapping author list

## Extractable Value

1. **The two-introductions resolution of the lineage A/B paradox, with a specific date estimate (18 November 2019, 95% interval 23 October-8 December 2019) for the first (lineage B) introduction** -- the paper's central, precisely quotable claim; directly usable as an anchor data point for a casebook note on when and how many times SARS-CoV-2 crossed into humans. [quick-win]
2. **The paper's own statement of the paradox it resolves** (lineage A closer to bat viruses but lineage B predominant in earliest human cases) -- useful for a casebook note to show why a single-introduction model was initially the more intuitive read of the genomic data, and what evidence moved the field's leading researchers away from it. [quick-win]
3. **The cryptic-circulation argument (via transmission-chain extinction-rate simulation) against long undetected pre-November-2019 human circulation** -- directly relevant to a casebook sub-question about how early SARS-CoV-2 could have been spreading in humans before recognition, a question that bears on both zoonotic-timing and lab-leak-timing arguments. [deep-dive]
4. **The explicit cross-reference to Worobey et al. 2022 for independent (spatial, non-genomic) corroboration of lineage A's market association** -- lets a casebook note accurately represent the two 2022 papers as a coordinated argument rather than citing either alone. [quick-win]
5. **The paper's own-stated limitation that the putative Huanan-market animal reservoir's genomic diversity was likely shallower than SARS-CoV-1/MERS-CoV reservoirs, making the multiple-introduction signature harder to detect by the same methods** -- an important self-declared methodological caveat for a casebook note not to elide when representing the paper's confidence level. [quick-win]

## Limitations (our opinion)

As a scientific paper making a phylodynamic/statistical inference, what was not (and could not be) tested: the paper infers introduction events and their dates from patterns in the observed genomic sample, not from direct sampling of an infected intermediate-host animal -- like the companion Worobey paper, it cannot supply a virological chain of custody, and its two-introduction conclusion rests on the assumption that the available early-sample genomic dataset is a sufficiently representative and complete record of early diversity (an assumption complicated by China's control over what samples and sequences were released, a point this paper's text does not itself address as a limitation on its own inference). Second, the shared-authorship pattern across this paper, the companion Worobey paper, and the 2020 Andersen et al. paper means a casebook note should not present the convergence of all three papers' conclusions as three independent scientific confirmations -- it is substantially the same core research group extending and cross-citing its own earlier work, which is a legitimate scientific practice but a different evidentiary structure than independent replication. Third, this is a modeling paper whose central date estimates depend on the specific phylodynamic rooting and simulation methods chosen; the paper's own "Limitations" subsection (not read in detail for this ingest -- see the snapshot's capture_note) likely addresses model-sensitivity questions a casebook note relying on the specific date range should eventually verify against.

## Recommended Next Action

Phase 3 (casebook rebuild): write stance-neutral notes per `kb/work/rebuild-from-scratch/README.md` coverage anchors, then rewrite this section to name this source's durable role and link the notes that rest on it.


Outstanding: the paper's erratum (Science, 2023-10-13) is neither captured nor read. Any claim in the casebook resting on this paper's specific numeric estimates is therefore uncorrected against it — a bounded but real provenance debt, since the erratum's scope is unknown to this KB.

