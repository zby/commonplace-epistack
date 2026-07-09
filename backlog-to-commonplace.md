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

**Case:** lhc

**What we built locally:** Capturing *Sancho v. DOE* (district-court order, Ninth Circuit memorandum) and contemporaneous press coverage forced nearest-fit classifications (`conceptual-essay`, `conversation-thread`) in the shipped `ingest-report` schema's `source_type` enum; each ingest report flags the mismatch in its Classification section.

**What it proved:** Legal and journalistic sources are core material for public-controversy casework (all three planned cases have them), and the enum cannot express them. The nearest-fit workaround validates but degrades retrieval — a search for court material has nothing to key on except tags.

**Ask:** Extend the shipped `source_type` enum (or make it open with a guarded default list) to cover at least: court-opinion / legal-filing, news-article, official-statement. Recurred across every source in the legal/press cluster; will recur in the covid case.

## 2026-07-09 — PDF-as-artifact + extraction-layer markdown is the workable capture shape for long documents

**Classification:** methodology note

**Case:** lhc

**What we built locally:** Full-verbatim markdown capture of papers failed twice in practice (model-output content filtering blocks mass verbatim reproduction; copyright forces trims of press content; 97-page PDFs exceed sensible context use). The working pattern, used for all five paper captures: store the downloaded PDF in the sources collection as the authoritative verbatim artifact, with a same-slug markdown snapshot as a navigational extraction layer (verbatim abstract + flagged load-bearing quotes + own-words per-section summaries + explicit capture_note documenting the division of labor and any unread pages).

**What it proved:** Captures validated clean, casebook notes could cite precisely (via the layer-marked convention above), and unread regions (G&M §§3–8) stayed visible as declared debt rather than silent gaps.

**Ask:** The `snapshot` type currently has no structured way to declare "authoritative sibling artifact + this file is extraction-layer"; agents improvised in `capture_note` prose. Consider a field for it, and framework-level guidance that snapshot fidelity has layers — this couples directly to the layer-aware locator ask above.
