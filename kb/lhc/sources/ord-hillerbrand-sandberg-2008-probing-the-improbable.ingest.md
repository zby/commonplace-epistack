---
description: "Ingest of Ord, Hillerbrand & Sandberg arXiv:0810.5515: risk estimates (incl. LHC safety reports) must be conditioned on the chance the argument itself is flawed; a methodology-level dissent."
source_snapshot: "kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md"
ingested: "2026-07-09"
type: ./types/epistack-ingest-report.md
domains: [lhc-safety, risk-assessment-methodology, philosophy-of-risk, global-catastrophic-risk]
---

# Ingest: Probing the Improbable: Methodological Challenges for Low-Probability High-Stakes Risks

Source: ord-hillerbrand-sandberg-2008-probing-the-improbable.md
Captured: 2026-07-09
From: https://arxiv.org/abs/0810.5515

## Classification

Genre: conceptual-essay -- classified as conceptual-essay rather than scientific-paper because its core contribution is a methodological/formal framing (a probability-theoretic argument about how to interpret risk-report estimates, plus a theory/model/calculation taxonomy) applied to a case study, rather than new empirical or physical results; it does not propose or test a physical model of black hole behavior the way the Plaga and Giddings-Mangano papers do. Borderline call: it does contain a formal probabilistic derivation (Section 2-3) that is closer to scientific-paper rigor than a typical essay; classified as conceptual-essay because its subject matter is risk-assessment methodology itself, not a testable claim about the physical world.
Domains: lhc-safety, risk-assessment-methodology, philosophy-of-risk, global-catastrophic-risk
Author: Toby Ord, Rafaela Hillerbrand and Anders Sandberg, all Future of Humanity Institute (Oxford) at time of writing -- a research group specializing in global catastrophic and existential risk analysis, not particle physics; the paper was later published in the peer-reviewed journal Risk Analysis (2010), per the paper's later publication history (not itself captured in this snapshot, which is the arXiv preprint). Distinct standing from the Plaga/Giddings-Mangano exchange: this is not a physicist disputing a physics calculation, but risk-methodology specialists arguing the *epistemic framing* of any such calculation -- including a technically flawless one -- is incomplete without accounting for the probability the argument itself contains an error.

## Summary

Ord, Hillerbrand & Sandberg argue that scientific risk reports systematically conflate two different quantities: the probability of a catastrophe given that the report's argument is sound, P(X|A), and the actual unconditional probability of catastrophe, P(X). Since expert arguments are not infallible, P(X) also depends on P(¬A) (the probability the argument itself is flawed) and P(X|¬A) (the probability of catastrophe if the argument fails) -- and for very-low-probability claims, this correction term can dominate the report's own headline number. They refine the usual model/parameter-uncertainty distinction into a three-way theory/model/calculation error taxonomy, ground each error type with historical examples (Castle Bravo, Kelvin's age-of-Earth estimate, the Ariane 5 failure, hospital dosing-error rates), and then apply the full framework to the LHC as their central test case: they walk through the true-vacuum, strangelet, and black-hole safety arguments, single out Giddings & Mangano's multi-sub-argument structure as methodologically strong, and then argue that even granting the safety report's technical soundness a generous 1-in-10,000 chance of being flawed, the implied bound on "probability of catastrophe given the argument is flawed" needed to keep total risk acceptable (below 0.15%) is asserted without independent substantiation anywhere in the existing literature. They conclude the existing safety report "should not be the final word," while explicitly declining to conclude the LHC is unsafe, and close with general recommendations (favor falsifiable predictions, prioritize independent reproduction, use adversarial red-team/blue-team review).

## Connections Found

This paper is the case's second-order objection, and the casebook treats it as a distinct branch rather than as one more entry in the physics dispute: it does not contest any calculation in LSAG or Giddings & Mangano — it praises the latter's multi-sub-argument structure — but argues that a safety report's bottom-line probability is conditional on the report's own argument being sound, so that the probability of an error in the argument dominates the stated risk bound. That is an attack on the *reliability of the safety argument*, which is why it attaches to every branch of the map at once and not to any single physical claim.

Its citation of Tegmark & Bostrom (2005) on anthropic corrections to the cosmic-ray argument remains an uncaptured source in this collection; the casebook carries it as a declared gap.

- [The Ord-Hillerbrand-Sandberg critique: safety arguments' own reliability](../notes/ord-hillerbrand-sandberg-argument-reliability-critique.md) — derived-from: the argument-reliability critique in full
- [Whether the LHC could produce a dangerous stable micro black hole](../notes/whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md) — evidence: the objection that attaches to the safety case as a whole rather than to a physical claim within it
- [Whether LHC heavy-ion collisions could produce dangerous strangelets](../notes/whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md) — evidence: the same second-order objection as it bears on the strangelet branch
- [CERN LSAG's argument from cosmic-ray exposure and its dependency chain](../notes/lsag-cosmic-ray-argument-and-its-dependency-chain.md) — evidence: the critique of what a dependency chain's bottom-line number can be taken to mean

## Extractable Value

1. **A general, reusable formal framework (P(X) = P(X|A)P(A) + P(X|¬A)P(¬A), plus the theory/model/calculation taxonomy) for representing "how much should a stated risk probability be trusted"** -- directly applicable as a lens for a casebook note structuring the whole LHC black-hole-fears case, not just the physics dispute; also potentially transferable methodology for how this KB itself represents contested quantitative claims across all three cases (LHC, COVID origins, eggs/cholesterol), worth flagging for the global kb/notes/ methodology layer per the backlog protocol if it proves to generalize beyond this one case. [deep-dive]
2. **A specific, quotable numeric bound applied to the LHC case** ("even with P(¬A) as low as 10⁻⁴, P(X|¬A) would have to be below 0.15% for the risk to be worth taking... it would seem overly bold to set this below 0.15% without some substantive argument") -- a concrete, attributable claim usable in a casebook note without needing to reconstruct the full derivation each time. [quick-win]
3. **Explicit praise for Giddings & Mangano's multi-sub-argument structure** as methodologically sound risk-bounding -- useful counterweight in a stance-neutral note: this paper's dissent is not "the physics is wrong" (it does not dispute G&M's specific calculations, unlike Plaga) but "the confidence expressed in the bottom-line conclusion outruns what has actually been independently substantiated." A casebook note should keep this distinct from Plaga's dissent to avoid collapsing two different kinds of critique into one "the critics said X" bucket. [quick-win]
4. **The Tegmark & Bostrom (2005) anthropic-correction citation for the RHIC/strangelet cosmic-ray argument** -- a pointer to a related but not-yet-captured source that would extend the casebook's coverage from black-hole risk specifically into the broader "cosmic ray argument" used across multiple LHC-fear sub-claims (strangelets, vacuum decay, black holes all lean on some form of the cosmic-ray-safety argument). [experiment]
5. **A general risk-communication recommendation set** (falsifiable predictions, independent reproduction, red-team/blue-team review) -- potentially relevant less to the LHC casebook itself and more to how this KB's own casebook notes should be structured to expose, rather than resolve, contested risk claims; a candidate methodology note for the global kb/notes/ layer once there is more casework to generalize from. [just-a-reference]

## Limitations (our opinion)

As a conceptual essay applying a formal probabilistic framework to a case study, its central open question is how to estimate P(¬A) and P(X|¬A) in practice -- the paper itself concedes these are "the most difficult component... to estimate" and its own worked LHC numbers (e.g. P(¬A)=10⁻⁴) are stated as illustrative rather than empirically derived for the specific LHC safety report; a casebook note should not present the paper's 0.15% bound as a measured finding about the actual LHC risk, only as an illustration of how sensitive the conclusion is to an input the paper cannot pin down. Second, the retraction-rate evidence used to bound P(¬A) (Cokol et al. 2007, biomedical journals) is drawn from a different scientific domain (biomedical literature) than theoretical particle-physics safety analysis, and the paper's own Section 3.2 flags that "different branches of science may have different retraction/error rates," without resolving whether physics safety-review papers should be expected to have higher or lower error rates than the biomedical baseline used -- a domain-transfer gap the paper acknowledges but does not close. Third, the paper explicitly declines to take a position on whether the LHC is actually unsafe, which means it cannot itself be cited as evidence for either the "LHC posed real risk" or "LHC was safe" position in a future casebook note -- its contribution is to methodology and epistemic framing, not to the object-level safety question, and a casebook note should attribute it accordingly (i.e., as commentary on how confident the debate's participants should be, not as a first-order claim about black hole physics).

## Recommended Next Action

Phase 3 (casebook rebuild): write stance-neutral notes per `kb/work/rebuild-from-scratch/README.md` coverage anchors, then rewrite this section to name this source's durable role and link the notes that rest on it.

The casebook note this ingest proposed now exists as a separate branch of the map, cross-referenced with — not merged into — the physics dispute, as recommended.

Outstanding: this paper's citation of Tegmark & Bostrom (2005) on anthropic corrections to the cosmic-ray safety argument is an uncaptured source, and it matters more than a routine reference would: an anthropic-selection objection bears on the cosmic-ray argument's evidential force in a way none of the captured physics sources address.

The paper's theory/model/calculation framework was separately considered as a candidate transferable methodology note for the global `kb/notes/` layer; it has not been written, and remains a live candidate rather than a settled decline.

