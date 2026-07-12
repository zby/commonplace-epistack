# Track B: source metadata and ingest compatibility

Status: **ready**

## Objective

Migrate existing ingest reports to the source genres now supported by Commonplace and check whether older `Connections Found` prose still satisfies the upgraded bounded-distillation guidance. This track owns source-analysis metadata and compatibility reporting; it does not change source snapshots, score neutrality, or prepare writer conditions.

The deterministic verbatim-quote checker is explicitly out of scope because it will be implemented directly in Commonplace.

## Work sequence

### B1. Inventory current source classifications

Build a table for every `.ingest.md` file across the LHC, COVID, and eggs cases containing:

- path and source title;
- current `source_type`;
- best available value in the upgraded enum;
- whether existing Classification prose describes the old value as a nearest-fit workaround;
- whether a more precise genre is still missing upstream.

Use the current shipped enum as the only allowed target vocabulary. Do not invent local values merely to make the table more precise.

**Evidence:** `track-b/source-type-inventory.md` with one row per ingest report and an explicit proposed action.

### B2. Reclassify newly supported genres

Apply only supported, semantically clear changes:

- court orders and judicial memoranda → `court-opinion`;
- journalistic coverage → `news-article`;
- agency announcements, guideline statements, and institutional statements → `official-statement` when that value accurately describes the document;
- keep meta-analyses and systematic reviews under `scientific-paper` until Commonplace supports a more specific evidence-synthesis genre;
- keep formal government and intelligence assessments at the least-wrong supported value while preserving the unresolved distinction in prose and backlog state.

Update Classification prose only when it explicitly claims that a now-supported value was unavailable. Do not revise substantive source analysis, connections, snapshots, or casebook notes in the same pass.

**Evidence:** focused metadata/prose diff and a before/after classification table.

### B3. Audit `Connections Found` compatibility

The refreshed ingest guidance requires compact, durable, settled source-role judgments rather than prospective inventories or copied connect candidates. Audit existing `Connections Found` sections for:

- references to notes that did not exist when the ingest was written but now do;
- prospective language such as “when notes exist” or “should connect to”;
- broad lists of other captured sources without a durable source-role judgment;
- references to generated connect reports;
- weak, speculative, duplicate, or stale edges.

This is an audit-first pass. Classify each section as `compatible`, `minor stale prose`, or `substantive redistillation needed`. Fix only minor, unambiguous stale prose during this track. Route substantive redistillation into explicit follow-up rather than casually rewriting the ingest analysis.

**Evidence:** `track-b/ingest-compatibility-report.md` with counts, cited examples, edits made, and deferred redistillation items.

### B4. Validate and reconcile the backlog

- Validate all three case source collections after metadata edits.
- Annotate the existing source-type backlog entries as partially adopted: `court-opinion`, `news-article`, and `official-statement` are now available, while evidence-synthesis, government-report, and intelligence-assessment distinctions remain open.
- Annotate the ingest/connect entry as adopted upstream, while preserving any local redistillation debt found in B3 as project work rather than an upstream gap.

**Evidence:** clean validation output for all source collections and backlog annotations linked to the inventory/report.

## Non-goals

- Do not implement or prototype quote checking here.
- Do not create an open or collection-local `source_type` extension.
- Do not re-ingest, rewrite, or replace source snapshots.
- Do not treat classification precision as epistemic adjudication.
- Do not rewrite substantive source analysis merely to make old files resemble the latest skill output.
- Do not block Track A's factorial preparation; ingest reports are not writer inputs in that experiment.

## Completion gate

Track B completes when:

1. every ingest report has an inventoried classification decision;
2. all clearly supported reclassifications and corresponding stale workaround prose are corrected;
3. every `Connections Found` section has a compatibility disposition;
4. all three source collections validate cleanly; and
5. the backlog distinguishes adopted source/ingest improvements from still-open genre gaps and local redistillation debt.
