---
description: "Ingest of CERN's public LHC overview page, the primary-source anchor for CERN's own public-facing safety claim and its link to the LSAG report."
source_snapshot: "kb/lhc/sources/cern-lhc-overview.md"
ingested: "2026-07-09"
type: ../../sources/types/ingest-report.md
source_type: practitioner-report
domains: [lhc-safety, official-statement, public-communication]
---

# Ingest: The Large Hadron Collider (CERN overview page)

Source: cern-lhc-overview.md
Captured: 2026-07-09
From: https://home.cern/science/accelerators/large-hadron-collider/

## Classification

Type: practitioner-report -- classified here rather than as scientific-paper because it is CERN's own institutional public-communication page (technical overview plus public FAQ), not a peer-reviewed or preprint scientific document; it describes what the organization built and operates, and states its own public risk position, without presenting original derivations. This is the closest analogue in this collection to a "first-person operator statement" from the entity at the center of the case.
Domains: lhc-safety, official-statement, public-communication
Author: CERN (institutional, unsigned). As the operating laboratory's own public page, it is the single most directly interested party's own public statement in the entire black-hole-fears case -- maximally authoritative on facts about the facility itself, but not an independent or neutral voice on the safety question it also answers.

## Summary

This is CERN's general public-facing technical overview of the LHC (specifications, magnets, vacuum system, collision sites, operations timeline, future upgrade plans), captured specifically for this case because its live FAQ accordion now hosts CERN's public safety statement -- the original dedicated safety-lhc URL now 404s and redirects content here. Two FAQ entries are safety-relevant: "Are LHC collisions safe?" (arguing LHC collisions reproduce naturally-occurring phenomena at astronomically higher rates than the LHC produces them, and citing "a commission of experts" -- i.e. LSAG -- whose report is linked directly, plus its endorsement by three physics societies) and "Can the LHC create a black hole?" (stating that general relativity forbids it, that speculative theories predicting microscopic black holes also predict immediate disintegration, and therefore no macroscopic accretion risk). The capture_note documents that the page's safety content is delivered via JS-rendered accordion panels that a first WebFetch pass silently dropped, requiring verification against raw HTML.

## Connections Found

kb/lhc/notes/ is empty (no casebook notes exist yet in any case namespace, per this repo's kickoff briefing). No connect discovery was run against casebook notes since there is nothing yet to connect to; this ingest instead records prospective connections for when casebook notes are written. Within kb/lhc/sources/, this page is the direct link-origin for lsag-2008-review-safety-lhc-collisions.md (already captured): the FAQ's "you can read the full report here" link points to https://cds.cern.ch/record/1111112, which is the LSAG report captured in this collection -- making this source the natural entry point a casebook note would use to establish that CERN's public safety claim explicitly delegates its technical justification to the LSAG report, rather than restating the underlying physics itself.

## Extractable Value

1. **CERN's own public, plain-language safety statement, source-attributable to the operating institution itself rather than to physicists writing about it** -- distinct in kind from the LSAG report (a commissioned expert review) and worth its own attribution line in a casebook note: "CERN states X" is a different claim than "LSAG concluded X," even though the former cites the latter. [quick-win]
2. **Documented evidence of a broken/redirected original safety URL**, i.e. that a dedicated safety-lhc page existed and now folds into the general overview page -- a minor but concrete fact about how CERN's public communication of this topic has changed over time, potentially relevant if a casebook note ever discusses how institutional public messaging on this topic evolved. [just-a-reference]
3. **The direct citation link from CERN's public FAQ to the LSAG report**, letting a casebook note show the citation chain from lay-audience claim to expert report explicitly, with both ends already captured in this collection. [quick-win]
4. **The specific claim that LSAG's report was "independently reviewed and endorsed by three other societies of physicists -- the American Physical Society, the UK Institute of Physics, and the German Physical Society"** -- a concrete, checkable claim about the report's institutional standing; flagged here as sourced only to CERN's own page and not independently verified against those societies' own statements (see Limitations). [experiment]
5. **A capture-methodology lesson**: the capture_note documents that default WebFetch summarization silently dropped JS-rendered accordion content on first attempt, requiring raw-HTML verification -- worth surfacing to the global kb/notes/ or kb/instructions/ as a transferable methodology point about snapshot tooling and JS-rendered FAQ/accordion content, separate from this case's substantive content. [experiment]

## Limitations (our opinion)

As an institutional public-communication page, its clearest limitation is that it is not an independent or neutral source on the safety question it answers: CERN is the operator of the facility whose safety it is asserting, so a casebook note should attribute claims here to "CERN states" rather than treating this page as equivalent evidentiary weight to the LSAG report it cites or to independent physics literature. Second, the safety FAQ entries are necessarily compressed for a lay audience (a few sentences each) and omit essentially all of the quantitative and mechanistic detail present in the LSAG report and the Giddings-Mangano paper (both already captured in this collection) -- a casebook note should not treat this page's brief claims ("it is impossible for LHC to produce black holes," "these particles would disintegrate immediately") as a complete statement of the technical argument, only as the public-facing headline of it. Third, the claim of independent endorsement by three physics societies is sourced here only to CERN's own restatement, not verified in this ingest against the societies' own original statements -- a casebook note relying on this specific claim should flag it as CERN-attributed pending independent verification, or seek out the primary endorsement statements if they exist.

## Recommended Next Action

When kb/lhc/notes/ casebook work begins, use this source alongside lsag-2008-review-safety-lhc-collisions.md as evidence for the institutional/official position in a stance-neutral note on the LHC black-hole safety debate (see the LSAG ingest's recommended next action for the suggested note), explicitly distinguishing "CERN's public claim" from "LSAG's expert report" as two related but distinct attribution points. Separately, consider filing the JS-rendered-accordion capture-methodology lesson (see Extractable Value item 5) as a short entry in kb/log.md or, if it recurs, a transferable global kb/notes/ methodology note about snapshot tooling and JS-rendered content -- it is not specific to this case.
