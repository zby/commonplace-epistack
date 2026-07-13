---
type: kb/types/type-spec.md
name: epistack-ingest-report
description: Epistack source ingest analysis with extended genre lenses and optional standing block
schema: ./epistack-ingest-report.schema.yaml
---

# Epistack ingest report

## Authoring Instructions

Use `epistack-ingest-report` for source ingestion analysis in the three epistack case namespaces. Extends the shipped ingest-report contract with Limitations lenses for epistack-only genres and an optional typed `standing` block for institutional sources.

- Set `type: ./types/epistack-ingest-report.md` from `kb/lhc/sources/`; from `kb/covid/sources/` or `kb/eggs/sources/` use `type: ../../lhc/sources/types/epistack-ingest-report.md`.
- Read `genre`, `capture_fidelity`, and `authoritative_artifact` from the paired snapshot — do not copy them into the ingest report.
- COVID institutional-cluster ingests carry a `standing` block per the schema below. Other cases omit `standing` unless a future worked case proves it load-bearing.

## Standing block

Records the *material* from which a reader could build a weighting — never a weighting. Every value must be defensible from the document. If a value can only be justified by arguing how much the source should be believed, it is wrong.

| field | records |
|---|---|
| `evidential_role` | distance from evidence: `primary-evidence`, `synthesis`, `commentary`, `adjudicative`, `relay`; combine with ` + ` when genuinely dual |
| `review_process` | filter passed: `peer-reviewed`, `editorial`, `internal`, `none` (name venue in prose after colon) |
| `mandate` | authority/remit, or `none` for authors in own capacity |
| `evidentiary_access` | what data/sites/records authors could and could not reach |
| `disclosed_interests` | funding, affiliation, conflicts — use `not-disclosed-in-document`, `not-captured`, or descriptive prose; never bare `unknown` |
| `uncertainty_convention` | how confidence is expressed |
| `independence` | shared authorship, derivation, coordinated packages, uncaptured rebuttals |

## Limitations Standards (epistack extensions)

Apply the shipped ingest lenses for shared genres. Additional lenses for epistack-only genres:

- **Commissioned safety reviews** — commissioning body's stake; conditional conclusions that depend on the review's own soundness; endorsement chains that are not independent replication.
- **Meta-analysis / evidence synthesis** — inclusion criteria, publication bias, whether the document is primary pooled data vs synthesis of published literature (eggs axis).
- **Advisory committee reports vs guideline reports** — advisory science vs binding policy; do not treat them as the same institutional act.
- **Government reports** — negotiated access, mandate limits, multilateral composition vs single-agency voice.
- **Intelligence assessments** — classified reporting readers cannot audit; element-by-element confidence votes; political stake of the assessing body.
- **Open letters** — co-signer selection; claims of openness vs adjudication of correctness.

## Template

```markdown
---
description: "{one-line retrieval filter}"
source_snapshot: "kb/{case}/sources/{slug}.md"
ingested: "{YYYY-MM-DD}"
type: ./types/epistack-ingest-report.md
domains: [{tag1}, {tag2}, {tag3}]
---

# Ingest: {source title}

Source: {filename}
Captured: {date from frontmatter}
From: {source URL from frontmatter}

## Classification

Genre: {genre from snapshot} -- {brief justification}
Domains: {tag1}, {tag2}, {tag3}
Author: {credibility signal}

## Summary

{One paragraph}

## Connections Found

{Compact prose naming durable role in current casebook}

## Extractable Value

1. **{item}** -- {why it matters}. [{effort}]

## Limitations (our opinion)

{Genre-appropriate limitations lens}

## Recommended Next Action

{One specific action}
```