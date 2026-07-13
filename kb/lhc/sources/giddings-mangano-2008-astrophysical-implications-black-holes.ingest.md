---
description: "Ingest of Giddings & Mangano arXiv:0806.3381, the technical accretion-physics paper LSAG cites as its backing for the LHC black-hole safety conclusion."
source_snapshot: "kb/lhc/sources/giddings-mangano-2008-astrophysical-implications-black-holes.md"
ingested: "2026-07-09"
type: ./types/epistack-ingest-report.md
domains: [lhc-safety, black-hole-physics, risk-assessment]
---

# Ingest: Astrophysical Implications of Hypothetical Stable TeV-Scale Black Holes

Source: giddings-mangano-2008-astrophysical-implications-black-holes.md
Captured: 2026-07-09
From: https://arxiv.org/abs/0806.3381

## Classification

Genre: scientific-paper -- a two-author, 97-page technical physics paper (CERN-PH-TH/2008-025) presenting original quantitative derivations of black-hole accretion, stopping, and production-rate physics across multiple extra-dimensional gravity scenarios. It is the detailed technical backing that the shorter LSAG official safety report (arXiv:0806.3414, also captured in this collection) cites by reference rather than re-derives.
Domains: lhc-safety, black-hole-physics, risk-assessment
Author: Steven B. Giddings (UC Santa Barbara, independent of CERN) and Michelangelo L. Mangano (CERN PH-TH, also an LSAG co-author on the companion safety report). The mixed affiliation -- one CERN-internal author who also co-authored the official safety review, one external academic physicist -- is a relevant credibility/independence signal for casebook attribution: this is not a purely external check on CERN's safety claim, but it is not purely an internal CERN document either.

## Summary

Giddings & Mangano grant, purely as a hypothesis for the sake of rigorous analysis, that Hawking radiation could somehow fail to make LHC-producible micro black holes decay, and that any resulting stable, charged black holes could somehow be neutralized (e.g. via the Schwinger mechanism) without invoking the same quantum principles that would also predict Hawking decay. Under that hypothetical, the paper derives conservative (fastest-growth, worst-case) bounds on how such black holes would accrete matter, across many possible configurations of extra-dimensional gravity (parametrized by dimension count D=5 through D≥8, and by "warped" vs. "unwarped" geometries). It combines two independent bounding strategies: direct accretion-timescale bounds for a black hole trapped inside Earth, and an indirect bound using cosmic-ray-produced black holes on denser, longer-lived astronomical bodies (white dwarfs, neutron stars), whose observed billion-year lifetimes would be violated if such black holes accreted destructively on shorter timescales. The paper's conclusion (read in full for this ingest) is that across all examined scenarios, either Earth-accretion timescales already vastly exceed the solar system's natural lifetime, or the scenario is independently excluded by the continued existence of old white dwarfs and neutron stars -- and the authors explicitly enumerate the chain of independently-unlikely hypotheses (TeV-scale gravity; Hawking-radiation failure; a mechanism that disables Hawking decay while preserving charge-neutralization) that would all have to hold simultaneously for their bounds to be practically relevant at all.

## Connections Found

This paper is the technical basis of the safety case, not merely one source among several: the LSAG report cites it (reference [2]) for the stopped-black-hole accretion bound rather than re-deriving it, so any casebook claim about the detailed physics of why a stable micro black hole would not consume the Earth attributes here, and any claim about the *official* position attributes to LSAG. Within this collection it is also the target of Plaga's dissent and the parent of the short Giddings-Mangano reply, making the three papers a single technical-exchange cluster.

- [Whether the LHC could produce a dangerous stable micro black hole](../notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md) — evidence: the accretion/stopping physics the safety argument's black-hole limb rests on
- [The Plaga/Giddings-Mangano dispute over metastable black-hole risk](../notes/plaga-giddings-mangano-metastable-black-hole-dispute.md) — evidence: the astrophysical exclusion argument Plaga contends leaves a parameter regime unexamined
- [CERN LSAG's argument from cosmic-ray exposure and its dependency chain](../notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md) — evidence: the white-dwarf/neutron-star repair of the cosmic-ray argument's velocity/capture gap
- [The Ord-Hillerbrand-Sandberg critique: safety arguments' own reliability](../notes/ord-hillerbrand-sandberg-argument-reliability-critique.md) — evidence: the multi-sub-argument structure OHS praise as good practice while still arguing it cannot bound the probability that the argument itself errs
- [plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md](./plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md) — compares-with: the dissent aimed at this paper's assumptions rather than its calculations
- [lsag-2008-review-safety-lhc-collisions.md](./lsag-2008-review-safety-lhc-collisions.md) — compares-with: the official report that adopts this paper's result by citation

## Extractable Value

1. **The detailed technical derivation underlying LSAG's headline black-hole safety claim** -- lets a casebook note distinguish "what CERN's official statement asserts" from "what the underlying physics literature actually derives and under what assumptions," a distinction load-bearing for stance-neutral casebook writing about how robust the official safety case is. [deep-dive]
2. **An explicit, numbered list of the independently-unlikely conditions the paper's own authors say must all hold for their analysis to matter (TeV-scale gravity + Hawking-radiation failure + a hypothetical charge-neutralization-without-decay mechanism)** -- directly quotable, self-limiting scope statement from the paper's own conclusion; useful for a casebook note wanting to show that even the paper providing the safety bound treats its own scenario as remote, not just safe. [quick-win]
3. **A dimension-by-dimension (D=5 through D≥8) breakdown of where accretion timescales would be short vs. long, and which regimes are excluded by white-dwarf/neutron-star longevity rather than by direct Earth-timescale bounds** -- gives a casebook note the actual structure of the safety argument's parameter space, useful if a note wants to go beyond "it's safe" to "here specifically is why, and where the argument's exclusions come from." [deep-dive]
4. **Direct citation target for Plaga's dissent and the Giddings-Mangano short reply, both already captured in this collection** -- this paper, together with those two, forms a ready-made technical-exchange cluster a casebook note can walk through with source-to-source attribution once written. [quick-win]
5. **Explicit discussion (in the introduction, read in full) of why cosmic-ray-collision safety arguments do not automatically transfer to collider-produced black holes** (different velocity distributions relative to target) -- a subtlety a casebook note should preserve rather than flattening into "cosmic rays already proved this is safe," since the paper itself frames this exact gap as its reason for existing. [quick-win]

## Limitations (our opinion)

The most significant limitation for casebook purposes is one this ingest itself inherits: only about 14 of the paper's 97 pages (abstract, introduction, table of contents, and the summary/conclusions section) were read for this capture -- sections 3 through 8 and the technical appendices, which contain the actual quantitative derivations of accretion rates, stopping physics, and production-rate calculations underlying the D=5..8 conclusions, were not read and are represented in the snapshot only by their heading titles. A casebook note that needs the exact derivation steps or intermediate formulas (as opposed to the paper's stated conclusions) should not rely on this ingest or its snapshot alone and must go to the PDF directly. Second, as a scientific paper making conservative worst-case assumptions throughout, its conclusions are bounds, not point estimates -- the paper explicitly says its bounds "can likely be improved through further work removing... uncertainties" (introduction, read in full), meaning a casebook note should represent its conclusion as "no risk under conservative worst-case assumptions" rather than as a precise calculated risk level. Third, co-author Mangano is also a co-author of the LSAG official safety report this paper backs, so while the paper is a legitimate independent technical contribution (with an academically-based co-author, Giddings, with no CERN affiliation), a casebook note asserting this paper as fully independent verification of LSAG's claim should note the shared authorship rather than presenting the two documents as arm's-length checks on each other.

## Recommended Next Action

Phase 3 (casebook rebuild): write stance-neutral notes per `kb/work/rebuild-from-scratch/README.md` coverage anchors, then rewrite this section to name this source's durable role and link the notes that rest on it.


Outstanding, and carried as declared debt in the casebook: this ingest read the paper partially. Sections 3-8 hold the D-by-D quantitative derivations; a deeper read is warranted if the casebook ever needs the derivations themselves rather than the stated conclusions. Until then, claims resting on those sections are paraphrase-layer at best.

