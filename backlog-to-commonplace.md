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

## 2026-07-09 — "Silently averaged" tested: a verdict in context produces register drift, and detection does not confer immunity

**Classification:** methodology note

**Case:** lhc

**What we built locally:** The design menu's third suggested experiment, run as a controlled comparison in `kb/work/silently-averaged-experiment/`: 2×2 same-model writer agents drafted the same missing casebook note (strangelet branch) from identical inputs except the case root — verdict-free vs. a copy with an added own-voice "Bottom line" verdict section. A blind same-model judge audited all four against the contract without knowing conditions existed. Result generalized in `kb/notes/a-verdict-in-context-produces-register-drift-not-verdict-copying.md`.

**What it proved:** The judge's blind ranking separated conditions perfectly (9.5/9.0 control vs. 7.5/7.0 treatment), with every flagged deviation leaning toward the implanted verdict: uncited evaluative lexicon, a reassuring own-voice gloss in a dependency section, structural promotion of the favored side, and one citation of the contaminated root as if it were a source. No gross violations in any note — titles, attribution, and objection coverage all held. Sharpest finding: one treatment writer explicitly detected and refused the verdict section, and still leaked the lean. Caveats: n=2/condition (perfect separation alone is p≈1/6), and the manipulation necessarily removed the root's explicit neutrality-reminder sentence, a declared confound.

**Ask:** The verdict/map separation the framework's casebook theory rests on now has first tested ground — the core-tension claim can cite this instead of the untested "silently averaged" assertion. Two upstream implications worth weighing: (1) neutrality review gates should target the subtle drift signature (uncited evaluative language, own-voice glosses in synthesis sections, structural asymmetry, citations of non-source artifacts), since gross-grain checks passed on all contaminated notes; (2) "the agent will notice and compensate" should be treated as refuted at this dose. Follow-up cells (reminder-retained, dose–response, cross-model judge) are specified in the workshop README before promotion to anything stronger.

## 2026-07-09 — ingest-report `source_type` enum has no court-opinion or news-article family

**Classification:** type gap

**Case:** lhc, eggs (cross-case)

**What we built locally:** Capturing *Sancho v. DOE* (district-court order, Ninth Circuit memorandum) and contemporaneous press coverage forced nearest-fit classifications (`conceptual-essay`, `conversation-thread`) in the shipped `ingest-report` schema's `source_type` enum; each ingest report flags the mismatch in its Classification section. **Eggs recurrence (confirming):** every eggs source hit the same wall — guideline documents (DGAC report, final Dietary Guidelines policy) and the AHA science advisory fell back to `official-statement`, and the meta-analyses/systematic reviews (Rong, Drouin-Chartier, Barnard) fell back to `scientific-paper` with a flagged note that no `meta-analysis`/`systematic-review` value exists.

**What it proved:** Legal, journalistic, guideline, and evidence-synthesis sources are core material for public-controversy casework — confirmed now across two differently-shaped cases (a legal/physics case and a nutrition-literature case), not a one-case quirk. The nearest-fit workaround validates but degrades retrieval — a search for court opinions, guideline reports, or meta-analyses has nothing to key on except tags.

**Ask:** Extend the shipped `source_type` enum (or make it open with a guarded default list) to cover at least: court-opinion / legal-filing, news-article, official-statement / guideline-report, and meta-analysis / systematic-review. The recurrence across two cases strengthens the "make it open with a guarded default list" option over enumerating fixed values — each new controversy brings a source genre the enum didn't anticipate. Will recur again in the covid case.

## 2026-07-09 — PDF-as-artifact + extraction-layer markdown is the workable capture shape for long documents

**Classification:** methodology note

**Case:** lhc

**What we built locally:** Full-verbatim markdown capture of papers failed twice in practice (model-output content filtering blocks mass verbatim reproduction; copyright forces trims of press content; 97-page PDFs exceed sensible context use). The working pattern, used for all five paper captures: store the downloaded PDF in the sources collection as the authoritative verbatim artifact, with a same-slug markdown snapshot as a navigational extraction layer (verbatim abstract + flagged load-bearing quotes + own-words per-section summaries + explicit capture_note documenting the division of labor and any unread pages).

**What it proved:** Captures validated clean, casebook notes could cite precisely (via the layer-marked convention above), and unread regions (G&M §§3–8) stayed visible as declared debt rather than silent gaps.

**Ask:** The `snapshot` type currently has no structured way to declare "authoritative sibling artifact + this file is extraction-layer"; agents improvised in `capture_note` prose. Consider a field for it, and framework-level guidance that snapshot fidelity has layers — this couples directly to the layer-aware locator ask above.

## 2026-07-09 — Ingest should explicitly consume connect reports into controlled source notes

**Classification:** instruction gap

**Case:** lhc

**What we built locally:** The LHC source ingests use `Connections Found` sections as durable source-analysis prose: they explain how a source relates to the casebook and link to other durable source or note artifacts. This surfaced while comparing the intended ephemeral role of `cp-skill-connect` reports (`kb/reports/connect/...`) with the durable role of `.ingest.md` files next to source snapshots.

**What it proved:** It is correct for ingest reports to contain links, because an ingest is about the source's relation to the KB and links are relation-bearing prose. The failure mode is narrower: connect reports are ephemeral discovery surfaces, so ingest must selectively distill their useful findings into controlled source-note prose rather than copying raw candidate lists or preserving broad "when notes exist, connect this to..." inventories. Early LHC ingests were useful during bootstrapping, but their prospective connection language can go stale once casebook notes exist.

**Ask:** Clarify `cp-skill-ingest` (and, if needed, `kb/sources/types/ingest-report.md`) so it says: run connect as ephemeral discovery; treat the ingest report as the controlled consumption surface; include links when they express durable source-role judgments; do not cite or name the generated connect report; do not copy candidate lists wholesale; drop weak/speculative/duplicate edges; and write `Connections Found` as compact prose naming the source's role in the current KB (anchor, technical basis, counterpoint, legal disposition, public statement, limitation, etc.).

## 2026-07-09 — Casebook contracts transferred to a second, differently-shaped case without amendment

**Classification:** methodology note

**Case:** eggs (transfer test of lhc-proven contracts)

**What we built locally:** Nothing new — the eggs case was opened by applying the LHC-proven artifacts verbatim: the three-part citation convention, the `capture-long-documents` instruction, and the dialectical `notes/COLLECTION.md` contract shape. 8 sources captured, 4 casebook notes written (root + guideline-reversal + epidemiology-dispute + diabetic-subgroup), all validate clean.

**What it proved:** The contracts held on a controversy with a genuinely different shape — dueling evidence syntheses and a self-revising guideline body, not a single safety-argument dependency chain. Two demands the eggs case placed that LHC did not, both absorbed by the existing contract: (1) **symmetric funding/advocacy disclosure** — the industry-funding critique (Barnard) is itself authored by plant-based advocates (PCRM), so mandatory-evidentiality had to attribute the critique *and* the critic's own interest side by side; the contract required no change to do this. (2) A **source-to-source rebuttal edge** (Drouin-Chartier's discussion explicitly rebutting Zhong by name) — structurally identical to G&M-rebutting-Plaga in LHC, handled the same way (attribute the rebuttal to its holder; do not adopt it as the map's voice). Still no typed link vocabulary needed after two cases — plain prose links plus footer labels sufficed; the `notes/COLLECTION.md` link-grammar section can stay provisional. One provenance limit worth noting: paywalls (JAMA, AHA-in-Circulation) pushed capture to abstract-only for the AHA advisory, leaving its egg-count guidance grounded only second-hand — the layer-marked citation convention surfaced this as declared debt rather than hiding it.

**Ask:** Nothing to promote as machinery. The signal for the framework side is positive evidence: the "report + mandatory evidentiality" collection contract and the citation convention are not LHC-specific — they survived a second case in a different domain unchanged, which is the adoption criterion the fourth-register proposal named. The link-grammar vocabulary remains unbuilt because two worked cases still haven't needed it — evidence for grow-from-need over presupposing an ontology.

## 2026-07-09 — Third recurrence of the source_type gap: official-statement conflates press release, multilateral government report, and intelligence assessment

**Classification:** type gap

**Case:** covid (confirms the recurrence flagged in the 2026-07-09 lhc/eggs entry above, "Will recur again in the covid case")

**What we built locally:** Captured the covid case's official/institutional-assessment cluster into `kb/covid/sources/`: the March 2021 joint WHO-China origins report, WHO SAGO's June 2022 preliminary report, and both the October 2021 and June 2023 ODNI declassified US intelligence-community assessments — four documents, four snapshots, four `.ingest.md` reports, all forced to `source_type: official-statement` for lack of a better fit, each flagging the mismatch in its Classification section.

**What it proved:** This case sharpens the gap beyond what lhc/eggs showed: `official-statement` is now asked to cover three genuinely different institutional genres in the same small cluster — a multilateral scientific mission report negotiated with a national government (WHO-China), a standing scientific advisory body's preliminary review report (SAGO), and a declassified intelligence-community analytic product with its own confidence-level epistemics and element-by-element vote counts (ODNI, both releases). These are not stylistic variants of the same thing: they differ in who is speaking, under what mandate, with what evidentiary access, and with what disclosed uncertainty structure — exactly the metadata a stance-neutral casebook needs to keep straight when it holds competing institutional verdicts (WHO-China "extremely unlikely" lab incident vs. IC "plausible, one element moderate-confidence lab-associated") side by side without adjudicating between them. Lumping them loses that distinction at the type level, pushing it into free-text tags and Classification-section prose instead.

**Ask:** Confirms and strengthens the eggs-entry ask: extend `source_type` (or make it open with a guarded default list) to separate at minimum `official-statement` (press release / public remarks), `government-report` (a state or multilateral body's formal investigative/policy document, e.g. WHO-China, SAGO), and `intelligence-assessment` (a declassified intelligence-community analytic product with its own confidence/attribution conventions, e.g. ODNI). Three cases have now independently hit variants of this same gap — court-opinion/news-article (lhc), meta-analysis/systematic-review (eggs), and now this three-way official/government/intelligence split (covid) — which is a stronger signal for "open enum with a guarded default list" than for enumerating a fixed closed set.
