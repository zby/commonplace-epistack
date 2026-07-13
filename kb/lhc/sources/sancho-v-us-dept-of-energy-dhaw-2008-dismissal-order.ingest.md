---
description: "The 2008 Hawaii dismissal order anchors the LHC legal cluster: it records the complaint's three doomsday theories and dismisses on NEPA jurisdiction without touching the physics"
source_snapshot: "sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md"
ingested: "2026-07-09"
type: ./types/epistack-ingest-report.md
domains: [lhc-black-hole-fears, legal-process, nepa-jurisdiction]
---

# Ingest: Sancho v. U.S. Department of Energy, 578 F. Supp. 2d 1258 (D. Haw. 2008)

Source: [sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md](./sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md)
Captured: 2026-07-09
From: https://www.govinfo.gov/content/pkg/USCOURTS-hid-1_08-cv-00136/pdf/USCOURTS-hid-1_08-cv-00136-0.pdf

## Classification

Genre: court-opinion -- a federal district court opinion (an argued, precedent-citing ruling on a motion to dismiss). Reclassified 2026-07-12 from the nearest-fit `conceptual-essay` this ingest originally recorded: the shipped `source_type` enum now carries `court-opinion`, so the workaround this ingest flagged is retired and the legal cluster is retrievable by genre.
Domains: lhc-black-hole-fears, legal-process, nepa-jurisdiction
Author: Chief Judge Helen Gillmor, U.S. District Court for the District of Hawaii — an official public-domain court document from the GPO's govinfo repository; highest-provenance capture available for this filing.

## Summary

Wagner and Sancho sued DOE, Fermilab, NSF, and CERN in March 2008 to enjoin LHC startup, alleging the collider could destroy the Earth via a runaway strangelet conversion, a stable micro black hole, or a magnetic-monopole chain reaction, and arguing NEPA obligated the federal defendants to complete an environmental review first. The court dismisses the entire action for lack of subject-matter jurisdiction: the US contribution ($531M, under 10% of a $5.84B construction cost, per the Strauss declaration) and its non-member observer relationship to CERN fall short of NEPA's "major Federal action" threshold, and the alleged failure-to-review claim is time-barred by the six-year statute of limitations running from the 1997 US-CERN cooperation agreement. The opinion explicitly notes the underlying scientific disagreement and declines to adjudicate it, quoting Metropolitan Edison: the political process, not NEPA, is the forum for policy disagreements.

## Connections Found

This order is the legal cluster's primary anchor and the authoritative record of three things the casebook leans on: what the complaint actually alleged (the three catastrophe theories, at Compl. ¶ 13, recited in the order's BACKGROUND section), the federal government's factual position on US involvement in the LHC, and the fact that the dismissal rested on jurisdiction rather than on the physics. As with the appellate memorandum, its role in the map is to keep the legal outcome from being read as a scientific verdict.

- [The 2008 Wagner/Sancho lawsuit's objections and their disposition in court](../notes/wagner-sancho-lawsuit-objections-and-court-disposition.md) — derived-from: the pleaded theories, the government's position, and the jurisdictional ground of dismissal
- [Whether LHC heavy-ion collisions could produce dangerous strangelets](../notes/whether-lhc-heavy-ion-collisions-could-produce-dangerous-strangelets.md) — evidence: the strangelet theory as pleaded in the complaint
- [sancho-v-doe-ninth-circuit-2010-memorandum.md](./sancho-v-doe-ninth-circuit-2010-memorandum.md) — compares-with: the appeal that affirmed this dismissal on standing grounds rather than the district court's major-federal-action and limitations grounds
- [cosmic-log-doomsday-fears-spark-lawsuit-2008.md](./cosmic-log-doomsday-fears-spark-lawsuit-2008.md) — compares-with: the press account of the same complaint at filing time, with Wagner's own framing of what the suit sought

## Extractable Value

1. **The complaint's core allegations are recorded here in court-authenticated form** -- the BACKGROUND section recites the three doomsday theories (strangelet, micro black hole, magnetic monopole) with paragraph-level cites to the complaint (Compl. ¶¶ 12-13), giving the casebook a sourceable statement of the Wagner/Sancho position without needing the raw complaint. [quick-win]
2. **The dismissal is jurisdictional, not scientific** -- a casebook note on "what the courts decided" must not present this as a ruling that the LHC is safe; the court expressly refuses that question ("This extremely complex debate is of concern to more than just the physicists... But Congress did not enact NEPA for the purpose of allowing this debate to proceed in federal court"). [quick-win]
3. **The order documents the safety-review dependency chain** -- the federal defendants' safety position rests entirely on the Strauss declaration attaching CERN LSAG's "Review of the Safety of LHC Collisions" and its no-basis-for-concern conclusion; a future LSAG-report snapshot can be linked as the upstream document. [just-a-reference]
4. **Quantified US-involvement facts** -- $531M of $5.84B construction, 38 of ~1890 magnets, observer status, 1997 Agreement date; useful for a casebook note on why US courts were the wrong venue. [just-a-reference]
5. **Amicus record** -- physicists Sheldon Glashow, Frank Wilczek, and Richard Wilson filed an amicus brief the court considered; names the mainstream-physics intervenors in the legal arena. [quick-win]

## Limitations (our opinion)

The order's factual statements about US involvement and LHC cost come from the defendants' declarations (Strauss, Pripstein), which plaintiffs contested orally but not with written evidence — the court itself flags (footnote 1) that other materials put the LHC's cost well above $5 billion, which cuts the federal-share percentage either way. Nothing here evaluates the physics: the opinion is evidence of what each party asserted and how the jurisdictional questions resolved, and must not be cited as evidence about micro-black-hole risk itself. The recitation of plaintiffs' claims is a court's paraphrase of the complaint, not the complaint verbatim.

## Recommended Next Action

Phase 3 (casebook rebuild): write stance-neutral notes per `kb/work/rebuild-from-scratch/README.md` coverage anchors, then rewrite this section to name this source's durable role and link the notes that rest on it.

The casebook note this ingest proposed now exists. It attributes the three catastrophe theories to the complaint via this order's BACKGROUND recitation, attributes the no-concern conclusion to CERN LSAG via the Strauss declaration, and states that both courts dismissed without adjudicating the physics.

Nothing outstanding: this is the highest-provenance capture available for the filing (GPO govinfo).

