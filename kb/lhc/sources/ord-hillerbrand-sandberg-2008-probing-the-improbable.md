---
source: https://arxiv.org/abs/0810.5515
description: "Ord, Hillerbrand & Sandberg (2008, Future of Humanity Institute) argue that low-probability catastrophic-risk estimates -- including the LHC black-hole safety literature -- must be conditioned on the probability that the underlying argument itself is flawed, proposing a theory/model/calculation error decomposition; a methodological-critique paper (not a physics rebuttal) in the LHC black-hole-fears case."
captured: 2026-07-09
capture: pdf-read
capture_note: "Captured as arXiv:0810.5515v1 (sole version, 30 Oct 2008; 18-page PDF). The PDF (sibling file, same slug) is the verbatim, authoritative capture of the full paper; this markdown file is a structural/navigational companion -- bibliographic metadata, the abstract quoted verbatim, full section structure, and per-section paraphrase, not a substitute for the PDF."
type: ./types/epistack-snapshot.md
genre: conceptual-essay
tags: [arxiv-preprint, risk-methodology, philosophy-of-science-preprint]
capture_fidelity: extraction-layer
authoritative_artifact: kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.pdf
---

# Probing the Improbable: Methodological Challenges for Risks with Low Probabilities and High Stakes

Authors: Toby Ord, Rafaela Hillerbrand, Anders Sandberg (Future of Humanity Institute, University of Oxford)
Source: https://arxiv.org/abs/0810.5515 (PDF: https://arxiv.org/pdf/0810.5515)
arXiv ID: 0810.5515v1 [physics.soc-ph]
Submitted: 30 Oct 2008
Subjects: Physics and Society (physics.soc-ph); History and Philosophy of Physics (physics.hist-ph); Popular Physics (physics.pop-ph)
Note: published as Ord, Hillerbrand & Sandberg, "Probing the Improbable," Risk Analysis 30(10), 2010 -- this snapshot captures the arXiv preprint version, not the journal typeset version.
Verbatim capture: see sibling PDF `ord-hillerbrand-sandberg-2008-probing-the-improbable.pdf` in this directory.

## Abstract (verbatim)

> Some risks have extremely high stakes. For example, a worldwide pandemic or asteroid impact could potentially kill more than a billion people. Comfortingly, scientific calculations often put very low probabilities on the occurrence of such catastrophes. In this paper, we argue that there are important new methodological problems which arise when assessing global catastrophic risks and we focus on a problem regarding probability estimation. When an expert provides a calculation of the probability of an outcome, they are really providing the probability of the outcome occurring, given that their argument is watertight. However, their argument may fail for a number of reasons such as a flaw in the underlying theory, a flaw in the modeling of the problem, or a mistake in the calculations. If the probability estimate given by an argument is dwarfed by the chance that the argument itself is flawed, then the estimate is suspect. We develop this idea formally, explaining how it differs from the related distinctions of model and parameter uncertainty. Using the risk estimates from the Large Hadron Collider as a test case, we show how serious the problem can be when it comes to catastrophic risks and how best to address it.

## Section structure

- **1. Introduction**
- **2. Probability Estimates**
- **3. Theories, Models and Calculations**
  - 3.1 Calculation: Analytic and Numeric
  - 3.2 Ways of modelling and theorizing
  - 3.3 Historical examples of Model and Theory Failure
- **4. Applying our analysis to the risks from particle physics research**
  - 4.1 True vacuum and strange matter formation
  - 4.2 Black hole formation
  - 4.3 Implications for the safety of the LHC
- **5. Conclusions**
- References (unnumbered alphabetical list, ~35 items)

## Per-section summary

**Section 1 (Introduction)** frames the paper's scope: low-probability, high-stakes risks generally, with the LHC risk debate as the paper's worked test case (RHIC also mentioned). States the paper's central methodological claim up front and previews the theory/model/calculation distinction developed in Section 3.

**Section 2 (Probability Estimates)** develops the core formal argument. Scientific risk reports report P(X|A) -- the probability of catastrophe X given that the report's argument A is sound -- not the unconditional P(X). Using the law of total probability, P(X) = P(X|A)P(A) + P(X|¬A)P(¬A), so even a report claiming P(X|A)=0 ("impossible") is consistent with P(X)>0 once argument failure is admitted. They estimate P(¬A) (chance the argument is flawed) is bounded below by academic-paper retraction rates (~0.001-0.01 under equal scrutiny, per Cokol et al. 2007) and argue the correction term can dominate the report's own headline estimate for risks with very low P(X|A) and high stakes -- illustrating with a worked example where a reported 1-in-a-billion risk revises upward to roughly 1-in-a-million once P(¬A)≈10⁻³ is included. Also notes the correction is not merely "more uncertainty" in an arbitrary direction: for a report claiming a *very low* risk, additional argument-failure probability can only push the estimate up, not down, because P(X|¬A) is generically higher than the claimed P(X|A).

**Section 3 (Theories, Models and Calculations)** argues the standard model/parameter-uncertainty dichotomy in risk analysis is too coarse, and proposes instead a three-way split of possible argument failure into theory error (the general background theory used, e.g. relativity or QCD, is inadequate), model error (the specific representation built from the theory, e.g. how the LHC-black-hole scenario is set up, is inadequate), and calculation error (mathematical/computational mistakes given a correct model). 3.1 surveys calculation-error base rates from other high-stakes technical domains (hospital dosing errors ~1-2%, software bugs including the Ariane 5 failure and a 9-year-latent Java binary-search bug, statistical errors in ~11% of a Nature/BMJ sample) to argue calculation error alone is not negligible even for careful experts. 3.2 distinguishes theory from model via breadth/generality and flags "expectation bias" (motivated reasoning toward a desired safety/danger conclusion) as a risk-assessment-specific hazard. 3.3 gives historical case studies of model failure (Castle Bravo's yield overshoot from a mismodeled lithium-7 reaction) and theory failure (Kelvin's age-of-Earth estimate, pre-radioactivity).

**Section 4 (Applying our analysis to particle-physics risks)** is the LHC-specific application. 4.1 covers true-vacuum-decay and strangelet risk, describing the "cosmic ray argument" (natural high-energy collisions already occur without observed catastrophe) and noting Tegmark & Bostrom's (2005) anthropic correction to that argument -- that survivorship/observation-selection effects mean Earth's survival so far is weaker evidence for safety than it first appears, revising the RHIC accelerator risk estimate from <2×10⁻⁹/year to <10⁻¹²/year after correction. 4.2 covers black-hole formation specifically, characterizing Giddings & Mangano (2008) as "a good example of how risks can be more effectively bounded through multiple sub-arguments" -- rapid decay (A1), charge-discharge incompatibility with dangerous non-evaporating black holes (A2), and astrophysical accretion-rate bounds (A3) -- and noting the combined argument is stronger than any one leg alone, though each individual leg has acknowledged weaknesses. 4.3 runs the paper's numerical framework against the LHC case: given ~6.5 billion potential deaths as the disaster stakes, they show that for the LHC risk to be "worth bearing" at even a lenient 1000-expected-death threshold, P(X|¬A)·P(¬A) must be below ~1.5×10⁻⁷, and argue that granting even an optimistic P(¬A)=10⁻⁴ (1-in-10,000 chance the safety argument is flawed) requires P(X|¬A) below 0.15% -- a value they say is asserted without substantive independent argument in the existing reports. They stop short of concluding the LHC is unsafe, instead concluding the existing safety report "should not be the final word" and that further interdisciplinary work is needed to pin down P(¬A) and P(X|¬A).

**Section 5 (Conclusions)** restates the general lesson (conservative point-estimates are not enough; robust risk estimation must account for theory/model/calculation error) and pre-empts two objections: that the argument proves too much (answered by noting most trivial-seeming actions, e.g. dropping a pencil, have no catastrophic mechanism and symmetric risk in both directions) and that the argument is self-underminingly recursive (answered by showing that even a 90% chance their own method is wrong still meaningfully changes the bottom-line estimate). Closes with practical recommendations: favor testable/falsifiable risk predictions, prioritize independent reproducibility of calculations and models, and use adversarial "red team/blue team" review to catch bias.

## Notable inline claims (verbatim, load-bearing)

> "What the report has told us is not the probability of the catastrophe occurring, but the probability of the catastrophe occurring given that the included argument is sound."

> "It would thus seem overly bold to suppose that the argument for the safety of the LHC was much lower than 10⁻³... Even with the value of P(¬A) were as low as 10⁻⁴, P(X|¬A) would have to be below 0.15% for the risk to be worth taking... It would thus seem overly bold to set this below 0.15% without some substantive argument."

> "However, our analysis implies that the current safety report should not be the final word in the safety assessment of the LHC."
