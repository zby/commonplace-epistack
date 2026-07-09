---
description: Maps the safety review's cosmic-ray argument — its methodology, the velocity/capture limitation both sides flag, the white-dwarf/neutron-star repair, and where each objection attaches
type: kb/types/note.md
tags: [lhc-case, argument-structure]
status: seedling
---

# CERN LSAG's argument from cosmic-ray exposure and its dependency chain

The cosmic-ray argument is the load-bearing structure of the LHC safety case: nature already performs collisions at and above LHC energies, and the survival of the bombarded bodies bounds the risk. This note maps that argument's structure — including the limitation acknowledged on both sides of the controversy and the repair built for it — and where each objection attaches. Whether the argument succeeds is not adjudicated here.

## The argument as its proponents state it

**The methodology (LSAG):** reason from what nature has already tested, rather than from unconstrained theory alone (LSAG snapshot §1, paraphrase layer). The quantitative core, verbatim: "Nature has already conducted the equivalent of about a hundred thousand LHC experimental programmes on Earth already – and the planet still exists." ([LSAG report](../sources/lsag-2008-review-safety-lhc-collisions.md), §2.) The report's abstract extends the sample beyond Earth: "We recall the rates for the collisions of cosmic rays with the Earth, Sun, neutron stars, white dwarfs and other astronomical bodies at energies higher than the LHC. The stability of astronomical bodies indicates that such collisions cannot be dangerous." (Verbatim.)

**CERN's public compression of the same argument:** "The Universe as a whole produces more than 10 million million LHC-like experiments per second. If such phenomena were dangerous or destructive, it would contradict what we see: stars, galaxies and the Earth still exist." ([CERN LHC overview page](../sources/cern-lhc-overview.md), safety FAQ, verbatim.)

## The acknowledged limitation — flagged by both sides

The naive Earth-survival version of the argument has a kinematic gap: cosmic-ray-produced objects are fast-moving relative to Earth, while collider-produced ones can be created nearly at rest and thus gravitationally trapped.

- **Giddings & Mangano (proponents) flag it themselves:** their introduction motivates the whole paper by noting that the cosmic-ray argument "does not automatically transfer" to LHC-produced, low-velocity black holes (G&M snapshot §1, paraphrase layer — [Giddings & Mangano 2008](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md)).
- **Wagner & Sancho (objectors) raise the same gap:** "those little bits of doomsday zip by too fast to cause any trouble. In the LHC, they say, the bad stuff could hang around long enough to be captured by Earth's gravity" ([Cosmic Log 2008](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md), verbatim).

The two parties agree on the gap and diverge on what follows from it: Giddings & Mangano derive a repair; the plaintiffs asked a court to halt operations pending review (see [the lawsuit note](./wagner-sancho-lawsuit-objections-and-court-disposition.md)).

## The repair: dense-body bounds

Giddings & Mangano's repair replaces Earth-survival with the survival of bodies dense enough to stop even fast cosmic-ray-produced black holes: white dwarfs and neutron stars. If stable black holes with dangerous accretion rates could be produced, cosmic rays striking those bodies "would then catalyze their decay on timescales incompatible with their known lifetimes" (abstract, verbatim). Their §9 conclusion works this through per extra-dimension count D, finding the potentially dangerous parameter ranges excluded by observed billion-year-old white dwarfs and neutron stars (G&M snapshot §9 summary, paraphrase layer, with the chain-of-hypotheticals passage quoted verbatim there). LSAG's report then cites and summarizes this result rather than re-deriving it (LSAG snapshot §4, paraphrase layer).

## Where the objections attach

- **Plaga attacks the repair's sensitivity:** his scenario-3 black holes would radiate at levels "too small to be astrophysically detectable (~10⁻⁷ of solar luminosity, undetectable against white-dwarf cooling)" — so dense-body survival would not exclude them (Plaga snapshot §3.3, paraphrase layer — [Plaga 2008/2009](../sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md)). He separately claims G&M's own mass-threshold constraint (M_min > 3 M₅) leaves sub-threshold black holes outside their exclusion (Plaga snapshot §4, paraphrase layer). Giddings & Mangano's rebuttal and the exchange's non-convergent end are mapped in [the dispute note](./plaga-giddings-mangano-metastable-black-hole-dispute.md).
- **Ord, Hillerbrand & Sandberg attack the argument's error budget, not its joints:** they note (reporting Tegmark & Bostrom's 2005 anthropic correction) that Earth's survival is weaker evidence than it appears once observation-selection effects are counted — survivors are the only ones who get to run the argument (Ord et al. snapshot §4.1, paraphrase layer — [Ord et al. 2008](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md)); and their central claim is that any such argument's headline probability must be discounted by the probability the argument itself is flawed (see [the argument-reliability note](./ord-hillerbrand-sandberg-argument-reliability-critique.md)).

## The dependency chain, compactly

LHC-is-safe conclusion (LSAG/CERN) ← Hawking decay of any produced black holes; and, independently of Hawking decay ← charged-black-hole stopping + neutral-black-hole dense-body bounds (Giddings & Mangano) ← observed longevity of white dwarfs / neutron stars + accretion/stopping derivations (G&M §§3–8, uncaptured in detail) ← the hypothetical chain G&M themselves name (TeV-scale gravity correct, Hawking radiation fails, suppression spares charge-neutralization). Plaga contests the dense-body-bounds link; Wagner/Sancho contested the naive Earth-survival link (which the proponents had already conceded and rerouted around); Ord et al. discount the chain as a whole.

## Gaps in this map

- The quantitative middle of Giddings & Mangano (§§3–8: stopping, accretion, production-rate derivations) is unread even in the captured PDF — every dependency above that passes through those sections rests on the snapshot's paraphrase of §§1 and 9.
- The Tegmark & Bostrom (2005) anthropic-correction paper is not captured; it enters only via Ord et al.'s report of it.
- LSAG's Fig. 1 (the cosmic-ray flux data grounding the "hundred thousand programmes" figure) is viewed but not reproduced in the snapshot; the underlying flux measurements are uncaptured.

---

Sources:

- [LSAG, Review of the Safety of LHC Collisions (2008)](../sources/lsag-2008-review-safety-lhc-collisions.md) — evidence: the cosmic-ray argument's canonical statement and quantitative core
- [CERN LHC overview page](../sources/cern-lhc-overview.md) — evidence: the institutional compression of the argument
- [Giddings & Mangano, Astrophysical Implications (2008)](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md) — evidence: the self-flagged limitation and the dense-body repair
- [Cosmic Log, "Doomsday fears spark lawsuit" (2008)](../sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md) — evidence: the objectors' statement of the same limitation
- [Plaga (2008/2009)](../sources/plaga-2008-metastable-quantum-black-holes-catastrophic-risk.md) — evidence: the sensitivity and threshold objections to the repair
- [Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) — evidence: the anthropic and argument-reliability discounts

Relevant Notes:

- [Whether the LHC could produce a dangerous stable micro black hole](./whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md) — the case root this argument map hangs under
