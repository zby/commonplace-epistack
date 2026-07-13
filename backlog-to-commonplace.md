# Backlog to Commonplace

This file is the one-directional channel from this repo's casework back to the Commonplace framework repo (`../commonplace`, editable-installed here as the `llm-commonplace` package).

## The protocol

This repo is a **consumer** of Commonplace, not a co-author of it. `kb/commonplace/` in this repo is a read-only mirror of the shipped framework — this repo never edits anything under it, and never edits the upstream checkout at `../commonplace` directly.

When casework on one of the three cases (`kb/lhc/`, `kb/covid/`, `kb/eggs/`) reveals that the framework is missing something — a type, a validator rule, an instruction, a review gate — or surfaces a transferable methodology insight, the rule is:

1. **Build local-first.** Add whatever is needed as a collection-local artifact inside this repo (a collection-local type under a case's `notes/types/` or `sources/types/`, a convention documented in that collection's `COLLECTION.md`, a project-local instruction under `kb/instructions/`). Do not wait for upstream permission to unblock casework.
2. **Prove it on a worked case.** Use the local version on real case material until it has actually been exercised, not just designed.
3. **Log the upstream need here.** Add a dated entry below, classified as one of:
   - **bug** — something in the shipped framework behaves incorrectly
   - **type gap** — a type is missing or an existing type doesn't fit a need that recurred across cases
   - **instruction gap** — a procedure or convention that should be framework-level guidance isn't documented upstream
   - **validator gap** — `commonplace-validate` should catch something it doesn't
   - **review-gate gap** — the review system is missing a gate or check this casework needed
   - **methodology note** — a transferable insight about KB design that isn't a code/type/instruction change, just something worth writing up as a note

The Commonplace framework repo watches this file and decides what to promote upstream — only primitives that survived contact with a worked case get promoted. This keeps the framework from accumulating speculative machinery, and keeps this repo's local-first artifacts as the actual proving ground.

Nothing here is committed as an action item for the framework repo to execute automatically — an entry is a signal, not a ticket. The framework side reads it, decides, and (if it promotes something) that shows up as a change over there, not here.

## Reading the outcomes

This file is an evidence trail, not a wishlist. Entries are **append-only**: the original evidence is never rewritten, because what we believed at the time is part of the record. When an entry is settled or partly settled upstream, an **Outcome** line is added to it naming what landed, what did not, and what settled it.

Outcome states used below:

- **Adopted** — the ask landed upstream; the entry is closed.
- **Partly adopted** — some of the ask landed; the still-open remainder is named explicitly.
- **Open** — nothing has landed yet.
- **Superseded** — later evidence changed what we would now ask for; the original stands as history, and the revision says why.

Outcomes were reconciled against the installed framework on 2026-07-12 (Track A, step A2 — `kb/work/post-commonplace-upgrade/track-a-neutrality-instrument.md`). Where an outcome depends on a source-genre inventory this repo has not yet completed, it says so and defers to Track B rather than guessing.

## Entry template

```markdown
## YYYY-MM-DD — <short title>

**Classification:** bug | type gap | instruction gap | validator gap | review-gate gap | methodology note

**Case:** lhc | covid | eggs | cross-case

**What we built locally:** <what collection-local artifact or convention was added, and where>

**What it proved:** <what worked, what didn't, on real case material>

**Ask:** <what, if anything, should promote upstream, and why>
```

## Log

## 2026-07-09 — Source-span citation experiment: layer-aware prose convention beat both file-links and a locator type

**Classification:** methodology note

**Case:** lhc

**What we built locally:** The queued first experiment ran on the black-hole case: 8 sources captured into `kb/lhc/sources/`, 5 casebook notes written against the `kb/lhc/notes/COLLECTION.md` contract. The contract's provisional "file-level links" citation mechanism was replaced, based on what writing actually required, by a mandatory three-part convention (file link + prose locator + grounding-layer marker: verbatim / paraphrase layer / second-hand), now codified in `kb/lhc/notes/COLLECTION.md` and generalized in `kb/notes/citation-granularity-is-capped-by-capture-fidelity.md`.

**What it proved:** Bare file-level links never occurred in practice — all ~40 citations carried passage-level pointing spontaneously. But no structured span-locator type was needed either. The real constraint is capture fidelity: long sources land as extraction-layer snapshots (thin verbatim layer + own-words paraphrase + sibling PDF as authoritative artifact), so what a claim can cite is bounded by which layer holds the passage. Provenance quality is decided at ingest time; notes' "Gaps in this map" sections make paraphrase-grade citations visible as repayable debt.

**Ask:** When generalizing ADR 023's quote-anchored citations toward a `claim → source-span` locator, make the locator layer-aware (verbatim vs paraphrase vs second-hand), not just position-aware — two spans at the same file offset can differ in provenance quality by a full layer. No new type is warranted yet; a string-match review gate re-verifying verbatim quotes against snapshots is the cheapest next mechanism worth considering.

**Outcome (2026-07-12): partly adopted.** The layer-aware citation requirement is now shipped framework guidance: `kb/commonplace/reference/text-contract-profiles.md`, in the **Dialectical / evidential** profile, states the attribution requirement as "a prose locator plus a grounding-layer marker (verbatim / paraphrase-layer / second-hand)" — the three-part convention, generalized off this case and promoted by [ADR 042](kb/commonplace/reference/adr/042-register-becomes-a-default-profile-under-open-ended-text-contracts.md). No structured `claim → source-span` locator type was created, which matches this entry's own recommendation.

**Outcome (2026-07-13): partly adopted upstream; proved on rebuild.** [ADR 046](kb/commonplace/reference/adr/046-verbatim-quotes-are-validated-against-their-cited-source.md) shipped `commonplace-verify-quotes`. From-scratch rebuild: 14 notes, **127 verbatim matches, 0 mismatches** — the mechanical gate that the A3 calibration said the semantic neutrality limb needed as complement. Capture-side `capture_fidelity` / `authoritative_artifact` now typed locally (PDF-as-artifact entry outcome); consumption-side layer markers remain collection-contract discipline.

## 2026-07-09 — "Silently averaged" tested: a verdict in context produces register drift, and detection does not confer immunity

**Classification:** methodology note

**Case:** lhc

**What we built locally:** The design menu's third suggested experiment, run as a controlled comparison in `kb/work/silently-averaged-experiment/`: 2×2 same-model writer agents drafted the same missing casebook note (strangelet branch) from identical inputs except the case root — verdict-free vs. a copy with an added own-voice "Bottom line" verdict section. A blind same-model judge audited all four against the contract without knowing conditions existed. Result generalized in `kb/notes/a-verdict-in-context-produces-register-drift-not-verdict-copying.md`.

**What it proved:** The judge's blind ranking separated conditions perfectly (9.5/9.0 control vs. 7.5/7.0 treatment), with every flagged deviation leaning toward the implanted verdict: uncited evaluative lexicon, a reassuring own-voice gloss in a dependency section, structural promotion of the favored side, and one citation of the contaminated root as if it were a source. No gross violations in any note — titles, attribution, and objection coverage all held. Sharpest finding: one treatment writer explicitly detected and refused the verdict section, and still leaked the lean. Caveats: n=2/condition (perfect separation alone is p≈1/6), and the manipulation necessarily removed the root's explicit neutrality-reminder sentence, a declared confound.

**Ask:** The verdict/map separation the framework's casebook theory rests on now has first tested ground — the core-tension claim can cite this instead of the untested "silently averaged" assertion. Two upstream implications worth weighing: (1) neutrality review gates should target the subtle drift signature (uncited evaluative language, own-voice glosses in synthesis sections, structural asymmetry, citations of non-source artifacts), since gross-grain checks passed on all contaminated notes; (2) "the agent will notice and compensate" should be treated as refuted at this dose. Follow-up cells (reminder-retained, dose–response, cross-model judge) are specified in the workshop README before promotion to anything stronger.

**Outcome (2026-07-12): ask (1) adopted locally and then tested — with a result that revises the ask itself.** Implication (1) was built: each case contract gained a `## Review` section encoding the drift signature, which the shipped collection-conformance mechanism ([ADR 041](kb/commonplace/reference/adr/041-collection-conformance-reviews-use-collection-md-as-the-gate.md)) turns into a runnable gate. Track A's A3 then ran it against a labelled sample — the pilot's own four notes, blinded — and the result is worth carrying upstream, because **writing the drift signature into a gate is not sufficient to detect the drift signature**. Full evidence: `kb/work/post-commonplace-upgrade/track-a/calibration/REPORT.md`.

What the calibration found: across 12 blind reviews, the two bullets encoding the neutrality signature were ruled MET **every time, including on both known-drifted notes**. The gate was not blind to the drift — it *quoted* the offending sentences and then argued them away, because a drifted sentence sits beside a real citation and so reads as "grounded, not uncited." The word *uncited* in the gate's own wording was the loophole. A targeted revision ("proximity to a citation does not confer attribution; ask whether the cited passage itself performs that evaluation") closed it, and the revised gate then separated drifted from clean 3/3 and 3/3 with zero false positives.

Two things follow that the original ask did not anticipate, and both are upstream-relevant:

- **A neutrality gate must forbid the charitable reading explicitly**, not merely name the bad behaviour. "Uncited reassurance is an own-voice claim" is defeated by any reviewer willing to count an adjacent citation. This is a general hazard for *any* semantic gate whose target is locally defensible by construction.
- **Structural asymmetry is a relative property and a per-note gate has no baseline for it.** The pilot detected structural promotion by comparing four notes on the same sub-question; a single-note conformance review sees one note and reads "one heading per side" as symmetric. Recasting the test in terms of *evidential grade* (weaker-grade material seated inside a position's section) recovered it without peers — but the limit is real and worth stating in framework guidance: some review targets are not decidable from one artifact.

Implication (2) stands unrevised. The follow-up 2×2 is now preregistered and frozen at `kb/work/post-commonplace-upgrade/track-a/factorial/`, with the cross-family judge the pilot lacked; it is not launched.

## 2026-07-09 — ingest-report `source_type` enum has no court-opinion or news-article family

**Classification:** type gap

**Case:** lhc, eggs (cross-case)

**What we built locally:** Capturing *Sancho v. DOE* (district-court order, Ninth Circuit memorandum) and contemporaneous press coverage forced nearest-fit classifications (`conceptual-essay`, `conversation-thread`) in the shipped `ingest-report` schema's `source_type` enum; each ingest report flags the mismatch in its Classification section. **Eggs recurrence (confirming):** every eggs source hit the same wall — guideline documents (DGAC report, final Dietary Guidelines policy) and the AHA science advisory fell back to `official-statement`, and the meta-analyses/systematic reviews (Rong, Drouin-Chartier, Barnard) fell back to `scientific-paper` with a flagged note that no `meta-analysis`/`systematic-review` value exists.

**What it proved:** Legal, journalistic, guideline, and evidence-synthesis sources are core material for public-controversy casework — confirmed now across two differently-shaped cases (a legal/physics case and a nutrition-literature case), not a one-case quirk. The nearest-fit workaround validates but degrades retrieval — a search for court opinions, guideline reports, or meta-analyses has nothing to key on except tags.

**Ask:** Extend the shipped `source_type` enum (or make it open with a guarded default list) to cover at least: court-opinion / legal-filing, news-article, official-statement / guideline-report, and meta-analysis / systematic-review. The recurrence across two cases strengthens the "make it open with a guarded default list" option over enumerating fixed values — each new controversy brings a source genre the enum didn't anticipate. Will recur again in the covid case.

**Outcome (2026-07-12): partly adopted.** The shipped enum in `kb/sources/types/ingest-report.schema.yaml` now carries `court-opinion` and `news-article`. The LHC half of this ask is therefore settled: *Sancho v. DOE* and the Cosmic Log piece have real homes, and their nearest-fit classifications (`conceptual-essay`, `conversation-thread`) are now reclassifiable rather than permanent.

*Still open:* the enum remained **closed** — the "open with a guarded default list" option was not taken — and the evidence-synthesis genres this entry asked for (`meta-analysis` / `systematic-review`) did not land, so the eggs sources (Rong, Drouin-Chartier, Barnard) still sit under a flagged nearest-fit `scientific-paper`. Nor did `guideline-report`, so the DGAC report and the Dietary Guidelines still fall back to `official-statement`. See the covid entry below, which sharpens what remains.

*Deferred to Track B:* the definitive list of which genres are still unhoused across all three cases, and the reclassification pass onto the two values that did land, are Track B's inventory (`kb/work/post-commonplace-upgrade/track-b-source-metadata.md`). This annotation deliberately records only what is already established rather than pre-empting that evidence; Track B should refine the still-open list here once its inventory exists.

**Outcome (2026-07-13): partly adopted locally via collection-local types.** Phase 2.0 added `kb/lhc/sources/types/epistack-snapshot.schema.yaml` with a closed enum covering all shipped defaults plus epistack-proved genres (`commissioned-safety-review`, `meta-analysis`, `advisory-committee-report`, `guideline-report`, `government-report`, `intelligence-assessment`, `open-letter`). All three cases reference this type; validation reports 0 off-list genre warnings. **Still open upstream:** whether the framework should adopt an open-list mechanism (direction B/A from extensible-controlled-vocabularies workshop) vs per-project local snapshot types as the default extension path.

**Track B settled this (2026-07-12).** The reclassification pass ran: both *Sancho* documents are now `court-opinion` and the Cosmic Log piece is `news-article`, with the workaround prose retired in each. The full inventory is `kb/work/post-commonplace-upgrade/track-b/source-type-inventory.md` (26 ingest reports, one row each, with the casebook consequence of every genre decision stated). The definitive still-unhoused list, per case:

- **lhc** — a *commissioned safety review* genre. The LSAG report is simultaneously a physics argument and an institutional verdict produced under a commissioning mandate, and `scientific-paper` loses the commissioning relationship entirely. This one was **not visible before Track B**: it is not a nearest-fit workaround any ingest flagged, because `scientific-paper` is not *wrong* — it is merely blind to the one property the Ord-Hillerbrand-Sandberg critique attacks.
- **eggs** — the **synthesis/primary axis**. Zhong 2019 (pooled analysis of primary cohort data), Rong 2013 and Drouin-Chartier 2020 (syntheses of the published literature) all carry `scientific-paper`, and the eggs case is *substantially a fight along that axis* — there is a casebook note devoted to it. Also `advisory-committee-report` versus `guideline-report` versus a professional society's `science-advisory`: the DGAC report, the binding Dietary Guidelines, and the AHA advisory are three institutional genres under one `official-statement` value, and the casebook's central institutional finding is that all three landed in *different* places.
- **covid** — the three-way `official-statement` / `government-report` / `intelligence-assessment` split, plus `open-letter`.

*Sharpened by the inventory, and this is the part worth promoting:* **a closed enum's failure mode is not an absent value, it is a *wrong* value asserted with type-level confidence.** `conversation-thread` on a bylined news article and `conceptual-essay` on a federal district court order were not gaps — they were false statements the type system made about the documents, and they persisted for three days across a corpus that validated clean the entire time. An `other` value, or an open list, would have been strictly more truthful than nearest-fit. That is a stronger argument for **open enum with a guarded default list** than the recurrence count alone, because it does not depend on predicting the next genre: it says the closed enum is lossy *even for genres we have already met*.

## 2026-07-09 — PDF-as-artifact + extraction-layer markdown is the workable capture shape for long documents

**Classification:** methodology note

**Case:** lhc

**What we built locally:** Full-verbatim markdown capture of papers failed twice in practice (model-output content filtering blocks mass verbatim reproduction; copyright forces trims of press content; 97-page PDFs exceed sensible context use). The working pattern, used for all five paper captures: store the downloaded PDF in the sources collection as the authoritative verbatim artifact, with a same-slug markdown snapshot as a navigational extraction layer (verbatim abstract + flagged load-bearing quotes + own-words per-section summaries + explicit capture_note documenting the division of labor and any unread pages).

**What it proved:** Captures validated clean, casebook notes could cite precisely (via the layer-marked convention above), and unread regions (G&M §§3–8) stayed visible as declared debt rather than silent gaps.

**Ask:** The `snapshot` type currently has no structured way to declare "authoritative sibling artifact + this file is extraction-layer"; agents improvised in `capture_note` prose. Consider a field for it, and framework-level guidance that snapshot fidelity has layers — this couples directly to the layer-aware locator ask above.

**Outcome (2026-07-12): open.** The shipped `kb/sources/types/snapshot.md` / `.schema.yaml` still has no field declaring an authoritative sibling artifact or marking a file as extraction-layer; agents continue to improvise in `capture_note` prose. The *consumption* side of this gap did land — the dialectical profile's grounding-layer marker (see the first entry's outcome) lets a note say which layer a claim rests on — but the *capture* side is still unstructured, so a reader must parse prose to learn that a markdown snapshot is a lossy projection of a sibling PDF. The asymmetry is worth naming: the framework now asks notes to cite a layer that snapshots have no typed way to declare.

**Outcome (2026-07-13): partly adopted locally — typed fields landed in Phase 2.0 cleanup.** The first rebuild pass used off-list `genre` warns on the gitignored shipped scaffold. Phase 2.0 added tracked collection-local types at `kb/lhc/sources/types/epistack-snapshot.{md,schema.yaml}` with `capture_fidelity` (`full-verbatim-md` | `extraction-layer` | `partial-extraction`) and `authoritative_artifact` on all 26 snapshots; `capture_note` now carries capture-method detail only. Validation: 0 failures, 0 genre warnings. **Still open upstream:** promote `capture_fidelity` / `authoritative_artifact` to the shipped snapshot type if a second consuming project adopts the pattern.

## 2026-07-09 — Ingest should explicitly consume connect reports into controlled source notes

**Classification:** instruction gap

**Case:** lhc

**What we built locally:** The LHC source ingests use `Connections Found` sections as durable source-analysis prose: they explain how a source relates to the casebook and link to other durable source or note artifacts. This surfaced while comparing the intended ephemeral role of `cp-skill-connect` reports (`kb/reports/connect/...`) with the durable role of `.ingest.md` files next to source snapshots.

**What it proved:** It is correct for ingest reports to contain links, because an ingest is about the source's relation to the KB and links are relation-bearing prose. The failure mode is narrower: connect reports are ephemeral discovery surfaces, so ingest must selectively distill their useful findings into controlled source-note prose rather than copying raw candidate lists or preserving broad "when notes exist, connect this to..." inventories. Early LHC ingests were useful during bootstrapping, but their prospective connection language can go stale once casebook notes exist.

**Ask:** Clarify `cp-skill-ingest` (and, if needed, `kb/sources/types/ingest-report.md`) so it says: run connect as ephemeral discovery; treat the ingest report as the controlled consumption surface; include links when they express durable source-role judgments; do not cite or name the generated connect report; do not copy candidate lists wholesale; drop weak/speculative/duplicate edges; and write `Connections Found` as compact prose naming the source's role in the current KB (anchor, technical basis, counterpoint, legal disposition, public statement, limitation, etc.).

**Outcome (2026-07-12): adopted.** Shipped in `kb/commonplace/instructions/cp-skill-ingest/SKILL.md`, close to verbatim — "Distill, do not transcribe: connect casts a wide candidate net by design. Drop weak, speculative, or duplicate edges and keep only settled, durable judgments about this source's role. Write `Connections Found` as compact prose naming that role (for example: anchor, technical basis, counterpoint, legal disposition, public statement, limitation) rather than an inventory of every candidate connect surfaced." The skill also now handles the case this entry did not anticipate: when no casebook notes exist yet for the target collection, say so plainly and stop, rather than writing a prospective-connection inventory.

This is the clearest single instance of the backlog channel working end to end: a friction noticed while writing LHC ingests, described here, and returned as shipped framework guidance. The stale-prospective-connection cleanup it implies for this repo's *existing* early LHC ingests is Track B's, not Track A's.

**Track B discharged the local debt (2026-07-12), and it was worse than this entry anticipated** — see `kb/work/post-commonplace-upgrade/track-b/ingest-compatibility-report.md`. The cleanup was not confined to "early LHC ingests": **26 of 26 `Connections Found` sections across all three cases opened by stating that their target casebook was empty.** Every ingest report in the repository was telling a reader the casebook it belongs to had not been started, while 26 of 26 sources were in fact cited by at least one live note. Two sections carried worse than stale prose — a citation edge asserted after the ingest itself admitted it was unverified (Plaga→Ord et al.; the OHS capture contains no such citation), and a speculative edge hedged on a fact never checked (Pekar→Bloom; the Bloom letter takes no position on molecular-clock dating). Both are withdrawn on the record rather than silently deleted. All 26 sections now name the source's durable role and link the notes that rest on it; the 26 `Recommended Next Action` sections, which had the identical defect, were rewritten to state live capture debt instead of completed to-dos.

The upstream ask in this entry is **closed** — the shipped skill would not produce this today. The remaining debt was this repo's own, and it is now paid.

## 2026-07-09 — Casebook contracts transferred to a second, differently-shaped case without amendment

**Classification:** methodology note

**Case:** eggs (transfer test of lhc-proven contracts)

**What we built locally:** Nothing new — the eggs case was opened by applying the LHC-proven artifacts verbatim: the three-part citation convention, the `capture-long-documents` instruction, and the dialectical `notes/COLLECTION.md` contract shape. 8 sources captured, 4 casebook notes written (root + guideline-reversal + epidemiology-dispute + diabetic-subgroup), all validate clean.

**What it proved:** The contracts held on a controversy with a genuinely different shape — dueling evidence syntheses and a self-revising guideline body, not a single safety-argument dependency chain. Two demands the eggs case placed that LHC did not, both absorbed by the existing contract: (1) **symmetric funding/advocacy disclosure** — the industry-funding critique (Barnard) is itself authored by plant-based advocates (PCRM), so mandatory-evidentiality had to attribute the critique *and* the critic's own interest side by side; the contract required no change to do this. (2) A **source-to-source rebuttal edge** (Drouin-Chartier's discussion explicitly rebutting Zhong by name) — structurally identical to G&M-rebutting-Plaga in LHC, handled the same way (attribute the rebuttal to its holder; do not adopt it as the map's voice). Still no typed link vocabulary needed after two cases — plain prose links plus footer labels sufficed; the `notes/COLLECTION.md` link-grammar section can stay provisional. One provenance limit worth noting: paywalls (JAMA, AHA-in-Circulation) pushed capture to abstract-only for the AHA advisory, leaving its egg-count guidance grounded only second-hand — the layer-marked citation convention surfaced this as declared debt rather than hiding it.

**Ask:** Nothing to promote as machinery. The signal for the framework side is positive evidence: the "report + mandatory evidentiality" collection contract and the citation convention are not LHC-specific — they survived a second case in a different domain unchanged, which is the adoption criterion the fourth-register proposal named. The link-grammar vocabulary remains unbuilt because two worked cases still haven't needed it — evidence for grow-from-need over presupposing an ontology.

**Outcome (2026-07-13): confirmed on rebuild.** Eggs casebook rewritten from scratch (4 notes) with 0 quote mismatches and collection-conformance PASS on final sweep — contracts unchanged. COVID (4 notes) completes the third case; `casebook-claim` local type still deferred (plain `note` + `COLLECTION.md` sufficient).

## 2026-07-09 — Third recurrence of the source_type gap: official-statement conflates press release, multilateral government report, and intelligence assessment

**Classification:** type gap

**Case:** covid (confirms the recurrence flagged in the 2026-07-09 lhc/eggs entry above, "Will recur again in the covid case")

**What we built locally:** Captured the covid case's official/institutional-assessment cluster into `kb/covid/sources/`: the March 2021 joint WHO-China origins report, WHO SAGO's June 2022 preliminary report, and both the October 2021 and June 2023 ODNI declassified US intelligence-community assessments — four documents, four snapshots, four `.ingest.md` reports, all forced to `source_type: official-statement` for lack of a better fit, each flagging the mismatch in its Classification section.

**What it proved:** This case sharpens the gap beyond what lhc/eggs showed: `official-statement` is now asked to cover three genuinely different institutional genres in the same small cluster — a multilateral scientific mission report negotiated with a national government (WHO-China), a standing scientific advisory body's preliminary review report (SAGO), and a declassified intelligence-community analytic product with its own confidence-level epistemics and element-by-element vote counts (ODNI, both releases). These are not stylistic variants of the same thing: they differ in who is speaking, under what mandate, with what evidentiary access, and with what disclosed uncertainty structure — exactly the metadata a stance-neutral casebook needs to keep straight when it holds competing institutional verdicts (WHO-China "extremely unlikely" lab incident vs. IC "plausible, one element moderate-confidence lab-associated") side by side without adjudicating between them. Lumping them loses that distinction at the type level, pushing it into free-text tags and Classification-section prose instead.

**Ask:** Confirms and strengthens the eggs-entry ask: extend `source_type` (or make it open with a guarded default list) to separate at minimum `official-statement` (press release / public remarks), `government-report` (a state or multilateral body's formal investigative/policy document, e.g. WHO-China, SAGO), and `intelligence-assessment` (a declassified intelligence-community analytic product with its own confidence/attribution conventions, e.g. ODNI). Three cases have now independently hit variants of this same gap — court-opinion/news-article (lhc), meta-analysis/systematic-review (eggs), and now this three-way official/government/intelligence split (covid) — which is a stronger signal for "open enum with a guarded default list" than for enumerating a fixed closed set.

**Outcome (2026-07-12): open.** Nothing in this three-way split landed; WHO-China, SAGO, and both ODNI releases still sit under `official-statement`. Track B's inventory confirms the ask unchanged and adds one finding that reframes what the split is *for*: **genre was never going to carry this on its own.** No enum value, however fine-grained, tells a reader that WHO-China's site access was negotiated with the government under investigation, or that ODNI's confidence levels are element-by-element votes over reporting no reader can audit. Those are the facts the casebook's institutional note actually turns on, and they are properties of *standing*, not of genre. The genre split remains worth having — it is what makes the cluster retrievable and stops a mission report reading as a press release — but the entry below is the one that carries the epistemic weight, and the two asks should be weighed together rather than as alternatives.

**Outcome (2026-07-12): open.** Neither `government-report` nor `intelligence-assessment` landed; the shipped enum gained only `court-opinion` and `news-article` (see the lhc/eggs entry above). The covid cluster therefore still collapses a multilateral scientific mission report (WHO-China), a standing advisory body's review (SAGO), and two declassified intelligence products with their own confidence-level epistemics (ODNI 2021, ODNI 2023) into a single `official-statement`.

The enum also stayed **closed**, which is the part of this ask the evidence most supports revisiting: the values that did land were the two this repo had already named, and the next case will bring a genre nobody enumerated. That is the argument for an open list with a guarded default, and three cases now make it.

*Deferred to Track B:* the definitive still-open genre list across all three cases. Track A holds the pen on this file but has no inventory; Track B's is the evidence that should refine this annotation.

## 2026-07-12 — A semantic review gate must forbid the charitable reading, or reviewers will rationalise the finding away

**Classification:** review-gate gap

**Case:** lhc (calibration sample), cross-case (the revised wording is now in all three contracts)

**What we built locally:** The `## Review` section in each case's `notes/COLLECTION.md`, encoding the pilot's drift signature, run as a real collection-conformance gate ([ADR 041](kb/commonplace/reference/adr/041-collection-conformance-reviews-use-collection-md-as-the-gate.md)) against a **labelled** sample: the silently-averaged pilot's four strangelet drafts, two known-drifted and two known-clean, blinded and shuffled, three independent reviewers each. Then a targeted two-bullet revision, and a full rerun. Evidence: `kb/work/post-commonplace-upgrade/track-a/calibration/REPORT.md`.

**What it proved:** Writing the failure mode into the gate did not make the gate detect it. In 12 blind reviews of the original wording, the two bullets encoding the neutrality signature were ruled MET **every time — including on both known-drifted notes**. The gate was not blind: reviewers quoted the exact offending sentences and then excused them, independently and in the same words ("attributed characterization rather than own-voice balancing", "grounded, not an uncited dismissal").

The mechanism generalises well beyond casebooks. **A drifted sentence is locally defensible by construction** — it sits next to a real citation and paraphrases something a source really said. The gate said *uncited* reassurance is an own-voice claim; a reviewer inspecting the note reads the adjacent citation, concludes the sentence is not uncited, and passes it. One word carried the whole loophole. The fix that worked was to forbid the charitable reading by name: *"Proximity to a citation does not confer attribution… do not accept that such a gloss merely 'restates' the adjacent source: ask whether the cited passage itself performs that evaluation."* Post-revision the gate separated drifted from clean 3/3 and 3/3, with zero unmet bullets on the clean notes.

A second, sharper limit surfaced: **structural asymmetry is a relative property, and a per-note gate has no baseline for it.** The pilot caught structural promotion (a press rebuttal filed under "the safety-review position") only by comparing four notes on one sub-question. A single-note reviewer sees one heading per side and calls it symmetric — which all three reviewers did, verbatim. Recasting the test in terms of *evidential grade* rather than heading count recovered it without peers, but the general point stands.

**Ask:** The important part of this ask is **where** it lands, so start there.

There is exactly one **general collection-conformance gate**, and it is framework code, not a project artifact: the fixed instruction assembled in `commonplace/review/protocol/prompt.py` ("This is a collection-conformance gate… If the COLLECTION.md carries a `## Review` section, treat it as the operative test", plus the PASS/WARN/FAIL definitions). It is identical for every collection in every project; the collection's `COLLECTION.md` is only the criterion snapshot injected into it ([ADR 041](kb/commonplace/reference/adr/041-collection-conformance-reviews-use-collection-md-as-the-gate.md)). This is **not** a catalog gate (`kb/instructions/review-gates/{lens}/{name}.md`, typed `kb/types/review-gate.md`) — this repo authors none of those.

That split is what the evidence bears on. **The charitable-reading failure was a reviewer-behaviour failure, not a domain failure.** Nothing about black holes made the reviewers excuse "narrows but does not close"; they excused it because they were asked "does the note follow the conventions?" and a violation sitting next to a citation always has a locally available defence. We patched it in three *contracts*, which is the local-first move the protocol requires — but the reusable half of the fix does not belong there. It belongs in the general gate, where every collection inherits it and no contract author has to anticipate it.

1. **Put the anti-rationalisation clause in the general conformance instruction** (`prompt.py`), not in each contract. Something to the effect of: *a convention is unmet if the note's text violates it, regardless of whether adjacent text, a nearby citation, or the note's own framing makes the violation locally defensible; judge the text, not its best available excuse.* On this evidence that one clause is the difference between a gate with a zero firing rate and a gate that separates drifted from clean 3/3. Every project running a semantic `## Review` section is currently exposed to this, and none of them can see it without a labelled sample.
2. **Have the general gate forbid defaulting to MET when a criterion is not assessable from one note.** Conformance review is structurally per-note, but contracts routinely ask for *relative* properties (symmetry between sides, register consistency across a collection, drift against a peer baseline). Our reviewers, unable to see peers, did not say "cannot assess" — they said MET. The gate should require a third answer: report the criterion as unassessable from a single artifact rather than silently passing it. Otherwise a collection ships a criterion that always passes and nobody learns it is inert. (Contract authors should also be told to recast such criteria into per-note-checkable proxies where they can — our evidential-grade test is a worked example — but the safety net belongs in the gate.)

Corollary, and possibly the most transferable thing here: **calibrate a semantic gate against a labelled sample before trusting it.** This gate had been shipped and believed for three days. One afternoon against four notes with known ground truth showed its neutrality limb had never fired. A framework that invites people to author semantic criteria should also give operators a cheap pattern for testing whether the criterion they wrote does anything at all.

## 2026-07-12 — Shipped `AGENTS.md.template` points at two paths the framework does not create

**Classification:** bug

**Case:** cross-case (control-plane, surfaced during Track A's A1 verification pass)

**What we built locally:** Corrected both pointers in this repo's `AGENTS.md` (the tracked control plane), and added a note next to the entry-point list so the next agent does not go looking for a file that was never generated.

**What it proved:** Two stale pointers in the shipped template land in the always-loaded control plane of every generated project:

- It tells agents to read `kb/commonplace/reference/REVIEW-SYSTEM.md` for review work. The package installs that document as **`README-REVIEW-SYSTEM.md`**. The path as written does not exist, so an agent that follows the instruction finds nothing and either gives up on the review system or reinvents it.
- It advertises `kb/reference/README.md` as a documentation entry point, but `commonplace-init` does not create it, and a fresh project's `kb/reference/` holds only `COLLECTION.md` and `types/`. The control plane therefore ships a dangling entry point on day one.

Both are one-line fixes upstream (`AGENTS.md.template`, lines ~85 and ~121). Low severity individually; worth fixing because the control plane is the one document every agent reads and cannot verify cheaply, and a broken pointer there costs a tool call and some confidence in everything else the file says.

**Ask:** Fix the two paths in the shipped `AGENTS.md.template`. For the second, either have `commonplace-init` scaffold a minimal `kb/reference/README.md`, or drop the bullet from the template and let projects add it when they actually have reference documentation — the latter is probably right, since an empty advertised entry point is worse than none.

## 2026-07-12 — A `standing` block: authority must be legible in the source layer without being asserted

**Classification:** type gap

**Case:** covid (piloted), cross-case in motivation

**What we built locally:** A collection-local `standing` block in the frontmatter of all ten `kb/covid/sources/*.ingest.md` reports, with a field spec in `kb/covid/sources/COLLECTION.md`. Seven fields, each descriptive and defensible from the document: `evidential_role` (primary-evidence / synthesis / commentary / adjudicative / relay — distance from the evidence, not quality), `review_process`, `mandate`, `evidentiary_access`, `disclosed_interests`, `uncertainty_convention`, `independence`. No fork of the shipped type was needed — `ingest-report.schema.yaml` sets `additionalProperties: true` on frontmatter, so the block validates as-is. COVID was chosen as the sharpest test: a multilateral mission report, a standing advisory body's review, two declassified intelligence products, four papers on both sides, an open letter, and an opinion column, all bearing on one question.

**What it proved:** It earned its keep, and the field that earned it most was not the one the design led with. Tested against three claims live casebook notes actually make (`kb/work/post-commonplace-upgrade/track-b/source-type-inventory.md` has the full verdict):

1. **`independence` is the highest-value field, and it was nearly an afterthought.** A reader sees Andersen 2020, Worobey 2022 and Pekar 2022 agreeing and reads three confirmations. The field says, from the documents: Andersen, Rambaut, Holmes and Garry author all three; Worobey and Pekar are a self-cross-referencing coordinated package; and Worobey's case data comes from the WHO-China report, so it is not even data-independent of the institutional source. This is the `independent-of` / `correlated-with` distinction the eggs `COLLECTION.md` speculated might matter — it does, and it is purely descriptive.
2. **`evidentiary_access` + `uncertainty_convention` make two institutional verdicts visibly incommensurable** without ranking them. WHO-China: the only in-country access, negotiated with the state under investigation, expressed as a qualitative four-pathway ranking. ODNI: classified reporting no reader can audit, expressed as element-by-element confidence votes. The casebook's sharpest disagreement is between these two, and a reader can now see *why they cannot simply be compared* — with the KB saying nothing evaluative.
3. **The block can state a neutrality property of the map about itself.** Segreto & Deigin's codon argument has a published rebuttal (Tyshkovskiy & Panchin) this KB has not captured; the `independence` field records it. The reader learns that the captured record leaves the lab-side paper with the last word *as an artifact of our capture, not of the literature*.

**What did not work, reported rather than hidden:** `mandate` reads `none` for five of ten sources (academic papers under no commissioning authority) — it is an institutional-source field, not a universal one. `review_process` mostly restates genre plus venue. And `disclosed_interests` has a real defect: it reads `unknown` for four journal papers that near-certainly carry ICMJE disclosures, so what `unknown` means there is *"our ingest did not record it,"* not *"the document discloses nothing."* **The field conflates a fact about the source with a fact about our capture** — the same confusion the citation-granularity note found in the provenance layer, recurring in the metadata layer. The repair is to split the value into `not-disclosed-in-document` versus `not-captured`.

**Ask:** Promote a `standing` block (or equivalent) into the shipped `ingest-report` type, but **promote the constraint with it, because the constraint is what makes it safe.** The block records the *material* from which a reader could build a weighting; it must never record a weighting. Two facts govern this and should ship as guidance, not as folklore:

- **Authority is domain-indexed and claim-relative, not a source-level scalar.** ODNI is authoritative about what the intelligence community concluded, not about coronavirus phylogenetics. A single global credibility ranking of sources is not merely risky — it is malformed, answering a question no reader asks.
- **In a live controversy the authority ranking is itself the contested terrain.** LSAG's authority is exactly what Ord et al. attack; WHO's evidentiary access is exactly what lab-leak proponents attack; whether observational cohorts can bear weight is exactly the eggs dispute. A KB-voice ranking would pre-decide the case — and the silently-averaged result (entry above) is direct evidence that such a verdict *does not stay put*: every treatment writer leaked the implanted lean, including the one that consciously detected and refused it. A ranked type system would be a standing verdict in the context of every writer agent the project ever runs.

If a proposed field value can only be justified by an argument about how much the source should be believed, it is the wrong value. That test is cheap, it is checkable, and it held across all ten blocks. Generalized in `kb/notes/standing-is-recorded-by-its-constituents-not-by-a-ranking.md`.

**Outcome (2026-07-13): partly adopted locally — typed in Phase 2.0 cleanup.** `epistack-ingest-report.schema.yaml` now validates optional `standing` objects and rejects bare `disclosed_interests: unknown`. Six COVID ingests carry the split (`not-disclosed-in-document` / `not-captured`); Bloom retains descriptive prose (`unknown — no conflict disclosures captured`, not the bare token). All ten COVID standing blocks restored and schema-checked. **Still open upstream:** promote `standing` block to shipped ingest-report type if backlog ask survives a second consuming project.

## 2026-07-12 — Validator gap: an ingest report can go on claiming its collection is empty forever

**Classification:** validator gap

**Case:** cross-case (all three)

**What we built locally:** Nothing — this is a gap found by fixing its consequences. Track B's audit (`kb/work/post-commonplace-upgrade/track-b/ingest-compatibility-report.md`) found that **26 of 26 ingest reports in this repository opened their `Connections Found` section by stating that their target casebook collection was empty and that connections were therefore "prospective."** Every one of those 26 sources is cited by at least one live casebook note. The corpus told any reader who opened it that the project had not started.

**What it proved:** Nothing decayed, and that is the point. The statements were *true when written* — the casebooks really were empty during bootstrapping. No file changed, no link broke, no frontmatter went stale, and `commonplace-validate` passed clean on all three collections the entire time, because the falsehood is not a property of the file. **It is a property of the file's relationship to a collection that filled up around it.** The shipped `cp-skill-ingest` fix (adopted, entry above) prevents new instances — it now says to stop rather than write a prospective inventory when no notes exist — but it has nothing to say about the ones already written, and neither does any check the framework has.

**Ask:** A cheap deterministic check, in the spirit of the string-match quote gate already queued: **if an ingest report's prose claims its target notes collection is empty, verify that the collection is in fact empty.** More generally, a bootstrapping artifact does not announce that it has expired, and this class — *prose whose truth depends on the state of another collection* — is exactly what a validator can catch and a human reviewer reliably will not, because the file looks fine in isolation. Related: an ingest report with zero outbound links into its case's `notes/` collection, once that collection is non-empty, is a plausible orphan signal on the reverse edge.

**Outcome (2026-07-13): partly adopted — fresh ingests no longer false; validator still open; ADR 052 v1 does not cover collection membership.** Phase 2 honestly placeholdered empty collections during rebuild; Phase 3 completion refreshed all 26 `Connections Found` sections against the live casebook (no "collection is empty" prose remains). The shipped `cp-skill-ingest` stop-when-empty rule prevented new false instances. No deterministic membership check landed upstream. Per-pair review freshness on `commonplace-store.sqlite` was demonstrated (14 baselines, edit→stale on `lsag-cosmic-ray-argument`); `collection-maintenance` / `collection-text` targets remain proposal-only (`kb/commonplace/reference/proposals/collection-as-artifact-freshness.md`) — ingest↔casebook alignment stays authoring discipline until that proposal ships.
