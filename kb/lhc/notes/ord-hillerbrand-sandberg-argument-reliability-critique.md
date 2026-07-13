---
description: Maps Ord, Hillerbrand & Sandberg's methodological critique that LHC safety reports estimate risk conditional on their own argument being sound, not unconditional risk
type: kb/types/note.md
tags: [lhc-case, methodological-critique, position-map]
---

# The Ord-Hillerbrand-Sandberg critique: safety arguments' own reliability

This note maps a distinct sub-question within the LHC black-hole controversy: not whether the physics in the safety reports is correct, but whether the reports' probability estimates are the right thing to be reporting in the first place. Toby Ord, Rafaela Hillerbrand and Anders Sandberg (Future of Humanity Institute, University of Oxford) raise this as an explicitly methodological point, using the LHC case as their worked example. The paper itself frames its target as the epistemics of risk reporting, not the physics — a framing this note attributes to the paper rather than asserting independently.

## The central claim: reports give P(X|A), not P(X)

The paper's core formal argument, stated in its abstract:

> "When an expert provides a calculation of the probability of an outcome, they are really providing the probability of the outcome occurring, given that their argument is watertight. However, their argument may fail for a number of reasons such as a flaw in the underlying theory, a flaw in the modeling of the problem, or a mistake in the calculations. If the probability estimate given by an argument is dwarfed by the chance that the argument itself is flawed, then the estimate is suspect."

([Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md), Abstract, verbatim.) Grounded in the snapshot's per-section paraphrase of Section 2: using the law of total probability, P(X) = P(X|A)P(A) + P(X|¬A)P(¬A), so even a report claiming P(X|A)=0 ("impossible" conditional on the argument being sound) is consistent with P(X)>0 once the possibility of argument failure is admitted. A direct verbatim statement of this point is available:

> "What the report has told us is not the probability of the catastrophe occurring, but the probability of the catastrophe occurring given that the included argument is sound."

([Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md), Notable inline claims, verbatim.) The paper also argues, per the snapshot's Section 2 paraphrase, that this correction is asymmetric: for a report claiming a very low risk, additional argument-failure probability can generally only push the estimate up, not down, because P(X|¬A) — the risk conditional on the argument being wrong — is generically higher than the claimed P(X|A) (Ord et al. §2, per-section paraphrase).

## The theory/model/calculation error decomposition

The paper proposes, per the snapshot's Section 3 paraphrase, that the standard model/parameter-uncertainty dichotomy used in risk analysis is too coarse, and offers instead a three-way split of ways an argument can fail: **theory error** (the general background theory used — e.g., relativity or QCD — is itself inadequate), **model error** (the specific representation built from that theory for the case at hand is inadequate), and **calculation error** (a mathematical or computational mistake given an otherwise correct model). They cite base rates from other high-stakes technical domains to argue calculation error alone is not negligible even among careful experts — for example hospital dosing errors around 1-2%, and statistical errors found in roughly 11% of a sampled set of Nature/BMJ papers (Ord, Hillerbrand & Sandberg §3.1, per-section paraphrase). They illustrate model and theory failure historically with Castle Bravo's yield overshoot from a mismodeled lithium-7 reaction, and Kelvin's pre-radioactivity age-of-Earth estimate (Ord, Hillerbrand & Sandberg §3.3, per-section paraphrase).

## The LHC-specific application

Applying the framework to the LHC case (Section 4, per-section paraphrase), the paper estimates P(¬A) — the probability that a safety argument's premises fail — is bounded below by academic-paper retraction rates, on the order of 10^-3 to 10^-4 under conditions of comparable scrutiny (citing Cokol et al. 2007). They then run their numerical framework against the LHC case specifically: taking roughly 6.5 billion potential deaths as the disaster's stakes, they argue that for the LHC risk to be "worth bearing" even at a lenient threshold of 1000 expected deaths, the correction term P(X|¬A)·P(¬A) must fall below about 1.5×10^-7. Granting an optimistic P(¬A) of 10^-4 (a 1-in-10,000 chance the safety argument itself is flawed) then requires P(X|¬A) to be below 0.15% — a bound they say the existing safety literature asserts without giving a substantive independent argument for it. Their verbatim statement of this threshold argument:

> "It would thus seem overly bold to suppose that the argument for the safety of the LHC was much lower than 10⁻³... Even with the value of P(¬A) were as low as 10⁻⁴, P(X|¬A) would have to be below 0.15% for the risk to be worth taking... It would thus seem overly bold to set this below 0.15% without some substantive argument."

([Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md), Notable inline claims, verbatim.)

## The paper's explicit non-conclusion

The paper is explicit, per the snapshot's Section 4.3 paraphrase, that it does not conclude the LHC is unsafe. Its stated conclusion is narrower — that the existing report is methodologically incomplete as a final word:

> "However, our analysis implies that the current safety report should not be the final word in the safety assessment of the LHC."

([Ord, Hillerbrand & Sandberg (2008)](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md), Notable inline claims, verbatim.) They call instead for further interdisciplinary work to pin down P(¬A) and P(X|¬A), rather than asserting either quantity is actually large.

## The paper's characterization of Giddings & Mangano's argument structure

The paper offers a positive characterization of the Giddings & Mangano safety argument, grounded in the snapshot's Section 4.2 paraphrase: it calls it "a good example of how risks can be more effectively bounded through multiple sub-arguments," decomposing it into three legs — rapid decay (A1), charge-discharge incompatibility with dangerous non-evaporating black holes (A2), and astrophysical accretion-rate bounds (A3) — and notes that the combined argument is stronger than any single leg alone, while also noting each individual leg has acknowledged weaknesses (Ord, Hillerbrand & Sandberg §4.2, per-section paraphrase; no verbatim passage for this characterization was available in the snapshot). *(This note's own reading:)* the paper's stated concern throughout is with how the multi-leg structure should be combined probabilistically, not with whether each individual leg's physics is right — the favorable characterization is offered within that methodological framework (Ord et al. §4.2, per-section paraphrase).

## Recommendations

Per the snapshot's Section 5 paraphrase, the paper closes with practical recommendations: favor testable/falsifiable risk predictions, prioritize independent reproducibility of calculations and models, and use adversarial "red team/blue team" review to catch motivated reasoning ("expectation bias") in risk assessments (Ord, Hillerbrand & Sandberg §5, per-section paraphrase).

## Methodological framing, attributed to the paper itself

This note treats the Ord/Hillerbrand/Sandberg critique as targeting the epistemics of the safety case — how a probability estimate should be interpreted and combined with the chance the underlying argument is wrong — rather than targeting the underlying particle physics. The paper states this framing directly, opening by distinguishing its methodological concern about probability estimation from a physics dispute, and closing (Section 5, per-section paraphrase) by pre-empting the objection that its argument "proves too much" against ordinary low-risk actions, which it answers by pointing to the absence of a comparable catastrophic mechanism in those cases (Ord et al. §5, per-section paraphrase). *(This note's own reading:)* that Section 5 move reads as scoped to argument structure rather than to disputing any specific physics calculation.

## Gaps in this map

- Several load-bearing propositions are grounded only in the snapshot's per-section paraphrase rather than a verbatim passage, because the markdown snapshot's verbatim layer is limited to the abstract and a short "Notable inline claims" list: the theory/model/calculation decomposition and its cited base rates (Ord, Hillerbrand & Sandberg §3), the historical case studies (§3.3), the P(¬A) retraction-rate bound and the 6.5-billion-stakes/1000-expected-death framing (§4.3), the characterization of Giddings & Mangano's A1/A2/A3 structure (§4.2), and the recommendations (§5). The authoritative verbatim text for all of these sits in the sibling PDF (`ord-hillerbrand-sandberg-2008-probing-the-improbable.pdf`), which has not been quote-mined for this note.
- This note captures the arXiv preprint version only (arXiv:0810.5515v1); the snapshot notes a later journal version exists (Risk Analysis 30(10), 2010) that is not captured and may differ.
- No response from Giddings & Mangano, LSAG, or any other safety-report author to this specific methodological critique is captured in this collection — whether the critique's characterization of their argument structure (A1/A2/A3) was ever addressed by them directly is not mapped here.
- Tegmark & Bostrom's (2005) anthropic-correction argument, which the paper cites (Section 4.1) as revising the RHIC accelerator risk estimate after correcting for observation-selection effects, is referenced but not itself captured in this collection.

---

Sources:

- [Ord, Hillerbrand & Sandberg (2008), "Probing the Improbable: Methodological Challenges for Risks with Low Probabilities and High Stakes"](../sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md) — evidence: the full methodological argument, the LHC-specific application, and the paper's own framing of its scope
- [Giddings & Mangano (2008), "Astrophysical Implications of Hypothetical Stable TeV-Scale Black Holes"](../sources/giddings-mangano-2008-astrophysical-implications-black-holes.md) — evidence: background on the multi-leg safety argument this critique characterizes as A1/A2/A3
- [LSAG (2008), "Review of the Safety of LHC Collisions"](../sources/lsag-2008-review-safety-lhc-collisions.md) — evidence: background on the official safety report this critique addresses as its worked example

Relevant Notes:

- [Whether the LHC could produce a dangerous stable micro black hole](./whether-lhc-could-produce-a-dangerous-stable-micro-black-hole.md) — case root under which this methodological critique sits
- [The Plaga/Giddings-Mangano dispute over metastable black-hole risk](./plaga-giddings-mangano-metastable-black-hole-dispute.md) — a physics-level dispute over one specific input to the safety argument this critique examines at the methodological level
- [The 2008 Wagner/Sancho lawsuit's objections and their disposition in court](./wagner-sancho-lawsuit-objections-and-court-disposition.md) — the legal wing of the same broader controversy, resolved without reaching either the physics or this methodological critique