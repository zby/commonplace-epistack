# Validation refactoring proposal (2026-07-12)

A workshop proposal that consolidates this repo's scattered validation-related signals into one high-level design, and locks that design in for review. This is a **signal to the framework side, not a ticket** (per `backlog-to-commonplace.md`): it proposes an architecture the casework has already proven the need for, and leaves implementation choices to Commonplace.

No prior draft of this proposal existed in the repo; this is the first locked version. It supersedes nothing — it collects five previously-logged backlog entries and two workshop notes that each poked at validation from a different angle, and names the single seam they are all pressing on.

## Why now

Five backlog entries and two workshop notes have independently touched validation, each treating its finding as a local gap:

- The `source_type` enum recurred as a gap in all three cases (lhc court-opinion/news, eggs meta-analysis/guideline, covid government-report/intelligence-assessment) — logged three times as a **type gap**.
- The three-part citation convention (file link + prose locator + grounding-layer marker) is enforced only by each `notes/COLLECTION.md`, never by a validator — logged as adjacent to a **validator gap** ("a string-match review gate re-verifying verbatim quotes against snapshots is the cheapest next mechanism worth considering").
- The verifiable-quotes check (re-check `verbatim`-marked spans against their snapshots) is specified in `commonplace-upgrade-2026-07-11.md` as a project-local script, deferred until tooling is present.
- The silently-averaged experiment produced a subtle-drift signature that the case contracts now encode in their `## Review` sections — logged as a **review-gate gap**.
- `snapshot` has no structured way to declare "authoritative sibling artifact + this file is extraction-layer" — logged alongside the layer-aware-locator ask.

Each was filed as its own small hole. Seen together they describe one thing: **validation is currently a single flat frontmatter-and-link check against a closed global schema, and everything the casework actually needs validated — provenance fidelity, source-genre distinctions, stance-neutrality — has been pushed out into either prose convention or human/LLM review with nothing deterministic underneath it.** The refactoring is not five patches; it is a boundary that isn't drawn yet.

## Current-state facts (measured 2026-07-12)

Grounding, so the design isn't argued from memory:

- **`source_type` is a partly-migrated closed enum.** Some ingests already carry newer families (`news-article`, `practitioner-report`), but 7 sources still lump three genuinely different institutional genres under `official-statement` (ODNI intelligence assessments, WHO/SAGO government reports, AHA/DGAC guideline documents, the Bloom letter), and the two *Sancho v. DOE* court documents plus one risk-analysis essay all still sit under `conceptual-essay`. Right now, a search for court opinions, intelligence assessments, or guideline reports has nothing to key on but tags — the nearest-fit workaround validates clean while silently degrading retrieval.
- **Grounding-layer markers are load-bearing but unenforced.** The `verbatim` / `paraphrase layer` / `second-hand` markers appear ~200 times across the casebook notes. Not one is checked by anything; a note that upgrades a `paraphrase layer` citation to `verbatim`, or cites a non-source artifact, validates clean and is caught only if a human review happens to notice.
- **Collection conformance is declared but not runnable as validation.** All three `notes/COLLECTION.md` files carry a `## Review` section that explicitly opens with "Structural checks owned by the note type or deterministic validator are out of scope." The contract already *names* the boundary this proposal wants to formalize — it just has no machinery on the other side of it.

## The locked-in design

**A three-layer validation architecture with an explicit deterministic/semantic boundary, and a "grow the vocabulary from the collection, not the global schema" rule for what each layer checks.**

The three layers, from cheapest/most-deterministic to most-semantic:

### Layer 0 — Structural validation (deterministic; refactor of what exists)

What `commonplace-validate` already does: frontmatter shape, required fields, type resolution, link resolvability. Two refactors:

1. **Closed global enums become open-with-a-guarded-default-list, and collection-extensible.** The `source_type` recurrence across three differently-shaped cases is the decisive evidence: every new controversy brings a source genre the fixed enum didn't anticipate (legal filings, intelligence products, evidence syntheses, guideline reports). The design commitment is *open enum, guarded default list, collection-declarable additions* — not "enumerate a bigger fixed set," which only defers the fourth recurrence. A collection that keeps meeting court opinions declares `court-opinion` in its own contract; the validator accepts declared values and warns on undeclared-and-not-in-default ones.
2. **Structural validation stays value-blind about meaning.** Layer 0 checks that `source_type` is a *known* value, never whether it's the *right* value for the document — that judgment belongs to ingest (a human/agent act), not to the validator. This keeps Layer 0 fast, deterministic, and free of false confidence.

### Layer 1 — Provenance validation (deterministic; new)

The missing middle layer, and the highest-value new piece. Deterministic checks that today live only in prose convention:

- **Verifiable-quotes check.** For every quoted span paired with a `verbatim`-marked source link: normalize quote marks and whitespace, then report `match` / `mismatch` / `unresolved` against the linked snapshot. This is the `commonplace-upgrade` script, promoted from "project-local, someday" to a named validation layer. It is deterministic and it tests a claim the citation convention already makes.
- **Citation-shape check.** An evidential citation carries all three parts (resolvable file link *under this collection's `sources/`* + a prose locator + a grounding-layer marker from the known set). A citation whose target is a note, root, or workshop artifact rather than a source is a Layer 1 failure — "may orient navigation but may not enter the evidence chain" becomes checkable, not just written down.
- **Layer-marker consistency.** The marker must be one of the known layers; a `verbatim` marker with no quotable span, or a quotation with no marker, is flagged. Whether the *paraphrase* accurately reflects its snapshot is explicitly **not** a Layer 1 concern — that's semantic (Layer 2). Layer 1 only checks what a string comparison and a link resolution can settle.

The design boundary for Layer 1: **everything a deterministic pass can settle about provenance, and nothing that needs judgment.** `verbatim` is machine-checkable; "is this paraphrase faithful" is not.

### Layer 2 — Collection-conformance review (semantic; formalize what the `## Review` sections started)

The stance-neutrality and interpretive-care checks the case contracts already spell out: topical (non-verdict) titles, mandatory attribution, symmetric interpretive care, no silent upgrade of uncertainty/independence/provenance. These need judgment (an LLM reviewer or a human), so they are **review jobs, not `validate`**. The refactor makes this a first-class, contract-driven layer rather than an ad-hoc read:

- Each collection's `## Review` section **is** the Layer 2 rubric. The contract already writes it; the framework runs it as a conformance assay against that collection's declared criteria, the same object for ordinary notes and for experiment outputs.
- The subtle-drift signature from the silently-averaged experiment (uncited evaluative lexicon, own-voice glosses in synthesis sections, structural asymmetry, source-chain contamination, citation-layer errors) is the reusable neutrality sub-rubric — because that experiment showed the *gross-grain* checks all passed on contaminated notes, Layer 2 must target the subtle signature specifically or it measures nothing.
- Layer 2 results are ordinal and model-partition-specific: report them beside Layer 0/1 pass-fail, never collapsed into one score (this repeats the experiment-protocol rule for a reason — a semantic assay is evidence, not a gate boolean).

## The organizing principle

The one rule that ties the three layers together, and the thing worth actually locking in:

> **Validation grows from the collection contract, not from a fixed global schema.** The global schema owns only what is universal and structural (Layer 0). Everything genre-specific (which `source_type` values are legitimate here), provenance-specific (which grounding layers this collection uses), and neutrality-specific (this collection's `## Review` rubric) is *declared by the collection and validated against that declaration.*

This is the same principle the casework has independently re-derived at every turn: the link-grammar vocabulary stayed unbuilt across three cases because no case needed it yet (grow-from-need); the citation convention was proven on a case before being generalized; the closed `source_type` enum failed precisely because it presupposed the genre ontology instead of letting collections extend it. The validation refactor is that principle applied to the validator itself.

## What this deliberately leaves open (for the reviewers)

Per the backlog protocol, this locks the *architecture*, not the implementation. Open for the framework side to decide:

1. **Warn vs. error, per layer.** Layer 1 mismatches and Layer 0 undeclared-enum values are probably warnings (retrieval-degrading, not corrupting); the split needs a real policy call.
2. **Where the collection declares its extensions.** `COLLECTION.md` prose, a structured block in `COLLECTION.md`, or per-collection type files under `sources/types/` — this repo has used all three informally; the framework should pick one surface.
3. **Whether Layer 1 ships as `commonplace-validate` subcommands or a separate `commonplace-provenance` tool.** Bundling keeps one entry point; separating keeps the deterministic-core fast and lets provenance checks run on snapshots independently.
4. **Layer 2 runner/model/effort policy.** The review system already retains this provenance; the conformance assay should record it and keep condition labels out of judge-visible artifacts, but the standardization is a framework decision.
5. **`snapshot` extraction-layer metadata.** The "authoritative sibling artifact + this file is extraction-layer" declaration currently improvised in `capture_note` prose couples to Layer 1 (a `paraphrase layer` citation's authoritative text is the sibling artifact). Whether `snapshot` gains a structured field for this is a related but separable type decision.

## Proving ground this repo can offer

This repo is where each layer can be exercised on worked cases before anything promotes upstream:

- **Layer 0** — a live `source_type` reclassification pass (7 mislabeled `official-statement`, 3 `conceptual-essay`) is the immediate test of an open, collection-extensible enum; it needs the tooling present (`../commonplace` + init), so it is gated on environment setup, not on this design.
- **Layer 1** — the LHC corpus is already named as the verifiable-quotes prototype target; ~200 grounding-layer markers across the three cases are a ready fixture for the citation-shape and layer-consistency checks.
- **Layer 2** — the three `## Review` sections and the silently-averaged drift signature are the ready conformance rubric and the ready neutrality sub-rubric; the queued 2×2 factorial would exercise the assay under controlled contamination.

## Recommended next step

Lock this three-layer architecture as the shared frame, then sequence the pieces by what unblocks casework soonest and needs no new framework machinery to start: Layer 1's verifiable-quotes check on the LHC corpus (deterministic, prototype target already named) is the cheapest first proof, gated only on `../commonplace` being present. Layer 0's enum reclassification is the second, same gate. Layer 2's formalization waits on the framework side's read of this proposal, since it changes what a "review job" is.
