# Workshop: post-Commonplace-upgrade casebook work

Status: **open** (2026-07-12)

## Goal

Turn the useful parts of the July 2026 Commonplace upgrade into tested casebook practice without coupling two independent lines of work. Track A hardens the semantic instrument needed by the next neutrality experiment. Track B reconciles source metadata and ingest guidance with the upgraded framework. Both can proceed concurrently and retain their own evidence.

## Parallel shape

| Track | Focus | Primary output | Can finish independently? |
|---|---|---|---|
| [A — neutrality instrument and factorial preparation](./track-a-neutrality-instrument.md) | Control-plane accuracy, backlog reconciliation, collection-conformance calibration, frozen 2×2 protocol | A calibrated secondary assay and launch-ready factorial package | Yes |
| [B — source metadata and ingest compatibility](./track-b-source-metadata.md) | The attribution layer: genre, a piloted standing block, and durable source-role judgments | Corrected source genres, standing legible without being asserted, a bounded ingest-compatibility report, and two upstream findings | Yes |

The tracks share the current casebook corpus but have disjoint write surfaces. Track A owns `AGENTS.md`, `backlog-to-commonplace.md`, the case `notes/COLLECTION.md` files, review outputs, and the new factorial materials. Track B owns case `.ingest.md` metadata and its compatibility report. Changes to source snapshots or live casebook note bodies are outside both tracks unless a new finding makes them necessary and the workshop records the scope change.

## Shared constraints

- Do not edit `kb/commonplace/`; it remains a read-only installed mirror.
- Do not adjudicate any of the three controversies.
- Preserve the completed silently-averaged experiment as pilot evidence; do not rewrite its conditions or results.
- Record concrete runner, model, effort, input hashes, retries, exclusions, and parse failures for new model-mediated work.
- Keep experimental condition assignments and shuffle keys outside writer and judge context.
- Do not infer `user-verified: true` from review results, validation, or the former note status.
- Validate only changed artifacts and affected collections unless a track explicitly calls for a broader assay.

## Coordination and convergence

The tracks run concurrently and converge only at workshop closure:

1. Track A must show that collection-conformance is usable as a secondary assay and freeze the primary rubric.
2. Track B must reconcile supported source genres, characterize the still-missing genres that are load-bearing for a dispute without forking the enum locally, pilot a descriptive standing block so that source weight is legible to a reader without being asserted by the KB, and verify that no stale prospective-connection prose is left standing in place of a durable source-role judgment.
3. Track A may reach its launch-ready gate without waiting for Track B because ingest reports are not writer inputs in the factorial. Launching model runs remains a separate decision, not automatic workshop execution.
4. Close the workshop only after both track reports are stable and any remaining upstream gaps are recorded.

## Work products

- `track-a-neutrality-instrument.md` — Track A procedure, evidence, and completion gate.
- `track-b-source-metadata.md` — Track B procedure, evidence, and completion gate.
- `track-a/` — calibration outputs and frozen factorial materials when created.
- `track-b/` — classification inventory and ingest-compatibility report when created.
- A closing section in this README comparing outcomes, remaining risks, and what should be promoted or retired.

## What closes the workshop

Close when both track completion gates are met, the convergence decision is recorded, durable findings are promoted to the appropriate notes/instructions/backlog entries, and temporary or superseded artifacts are identified for deletion. Closure does not require actually running the factorial; a launch-ready, preregistered package is a valid Track A endpoint.

## Results

**Track A: complete (2026-07-12).** Report: `track-a-neutrality-instrument.md` (status section), `track-a/calibration/REPORT.md`, `track-a/factorial/PREREGISTRATION.md`.

The headline is not the one the track expected. The `## Review` gate, run against a labelled sample for the first time, **did not detect the drift signature it was written to detect** — across 12 blind reviews its two neutrality bullets were ruled MET every time, including on both known-drifted pilot notes. It was not blind to the drift; it quoted the offending sentences and rationalised each one away, because a drifted sentence sits beside a real citation and so reads as "grounded, not uncited." A targeted two-bullet revision closed that loophole; the revised gate now separates drifted from clean 3/3 and 3/3 with zero false positives on clean notes.

Running the revised gate over the live corpus then produced the uncomfortable finding: **14 of 14 casebook notes warn**, and the findings hand-verify as real (uncited own-voice glosses, an uncited evidence-independence claim in the eggs meta-analysis note, sibling notes inside evidence chains, quotation marks on paraphrase-layer text). The v1 gate had passed 10 of those 14. Per the track's non-goals no note was repaired — the warn queue is a repair backlog for a separate pass, and repairing during calibration would have destroyed the calibration sample.

Track A's completion gate is met: control plane corrected, backlog annotated as an evidence trail, calibration verdict documented with its limits (the v2 sensitivity number is **in-sample** — the revision was fitted on the only labelled sample we have), and the 2×2 preregistered and byte-frozen at `track-a/factorial/`. **It is not launched**; launching is the user's decision.

**Track B: complete (2026-07-12).** Report: `track-b-source-metadata.md` (status section), `track-b/source-type-inventory.md`, `track-b/ingest-compatibility-report.md`.

Track B's headline is also not the one it expected. The three supported reclassifications were the easy part and took minutes (both *Sancho* documents → `court-opinion`, Cosmic Log → `news-article`). The two real findings came from elsewhere:

**The source layer was telling every reader that the casebooks did not exist.** All 26 `Connections Found` sections opened by stating their target notes collection was empty and that connections were "prospective" — while all 26 sources were in fact cited by live casebook notes. Nothing had decayed: the statements were true when written, no link broke, no frontmatter went stale, and validation passed clean throughout, because the falsehood is not a property of the file but of the file's relationship to a collection that filled up around it. Two sections were worse than stale — an asserted citation edge the ingest itself had admitted was unverified (and which turns out not to exist), and a speculative edge hedged on a fact never checked. Both are now withdrawn on the record. This produced a **validator-gap** entry upstream: an ingest claiming its collection is empty is checkable against whether it is.

**Genre cannot carry standing, and the standing block earned its keep — via a field that was nearly an afterthought.** The `standing` block piloted on the ten COVID ingests proved out on claims live notes actually make, and the highest-value field was `independence`: it records, from the documents, that the three zoonotic papers share four authors, that two are a self-cross-referencing package, and that one draws its case data from the WHO report — so "three papers agree" is one research programme, not three confirmations. A credibility ranking would have concealed exactly that. The negative results are reported too: `mandate` is vacuous on academic papers, and `disclosed_interests: unknown` turned out to conflate "the document discloses nothing" with "our ingest didn't record it" — capture debt laundering itself into source description.

Track B's completion gate is met: every ingest inventoried with its casebook consequence stated, all supported reclassifications applied, the standing block piloted with a verdict, every `Connections Found` section dispositioned and both live defects fixed, all four collections validating clean, the backlog distinguishing adopted from still-open with two new entries, and the durable note written (`kb/notes/standing-is-recorded-by-its-constituents-not-by-a-ranking.md`).

### Both tracks' write surfaces stayed disjoint

As designed. Track B touched only case `.ingest.md` files, `kb/covid/sources/COLLECTION.md`, the backlog, and one new global note. It did not touch note bodies, snapshots, or Track A's frozen factorial materials — so the 14-warn repair queue and the preregistered 2×2 are both undisturbed.

### What the two tracks jointly surface

Both tracks found the same shape of problem in different layers: **an artifact that was correct when written, is still internally consistent, still validates, and is now false.** Track A found a review gate that quoted drifted sentences and rationalised them away; Track B found 26 ingest reports describing a repository state that had ceased to exist. Neither is detectable by any check the framework currently has, and both were invisible precisely because nothing was broken. That is the cross-track finding worth carrying into whatever closes this workshop.

### What Track A hands to Track B

- The `source_type` backlog annotations record only what is already established (`court-opinion` and `news-article` landed; `meta-analysis`/`systematic-review`, `guideline-report`, `government-report`, `intelligence-assessment` did not; the enum stayed closed). The still-open genre list is deliberately left for Track B's inventory to refine rather than guessed at.
- The shipped `cp-skill-ingest` now carries the bounded `Connections Found` guidance this repo asked for, close to verbatim. The stale prospective-connection prose in this repo's *existing* early LHC ingests is therefore Track B's cleanup, and the upstream guidance to do it by is now in place.

### Open risk worth naming at closure

The repair pass implied by the 14 warns is real work that neither track owns. It should not be folded into Track B (whose write surface is ingest metadata, not note bodies), and it must not be done before the factorial is launched if the factorial's writer-visible inputs are to stay reproducible against the frozen manifest — the manifest pins source hashes, not note-body hashes, so repairs to `kb/lhc/notes/` are safe for the factorial, but repairs to the four *sources* it names are not.
