---
type: kb/types/type-spec.md
name: epistack-snapshot
description: Epistack casebook source capture with project genre vocabulary and typed capture fidelity
schema: ./epistack-snapshot.schema.yaml
---

# Epistack snapshot

## Authoring Instructions

Use `epistack-snapshot` for external source captures in the three epistack case namespaces (`kb/lhc/sources/`, `kb/covid/sources/`, `kb/eggs/sources/`). This type extends the shipped snapshot contract with a closed genre vocabulary proved across three controversies and typed capture-fidelity fields for the PDF-sibling pattern.

A snapshot is stamped by capture tooling or manual capture per `kb/instructions/capture-long-documents.md`. It preserves source content and capture metadata without analysis; analysis belongs in an adjacent `epistack-ingest-report`.

## Metadata

- Set `type: ./types/epistack-snapshot.md` from artifacts in `kb/lhc/sources/`; from `kb/covid/sources/` or `kb/eggs/sources/` use `type: ../../lhc/sources/types/epistack-snapshot.md`.
- Set `source`, `captured`, and `capture` as in the shipped snapshot spec.
- Set `genre` from the vocabulary below — the single authoritative genre record; ingest reports read it and do not copy it.
- Set `capture_fidelity` to declare how much of the source this markdown file faithfully carries (see Capture fidelity).
- Set `authoritative_artifact` when `capture_fidelity` is `extraction-layer` or `partial-extraction` and a sibling PDF or other verbatim file holds the full text.
- Use `capture_note` for capture-method detail (pages unread, paywall workarounds, second-hand upgrade history) — not as the only record of fidelity layer or authoritative artifact.
- `tags` are optional topical tags only; never duplicate genre in `tags`.

## Genre

Closed vocabulary for epistack casework (meanings match the shipped snapshot spec where values overlap):

| Value | Use |
|---|---|
| `scientific-paper` | Peer-reviewed papers, preprints, correspondence with methodology or data |
| `practitioner-report` | Operator or builder describing what they built and operate |
| `conceptual-essay` | Framings, analogies, methodological critique without primary data |
| `design-proposal` | RFCs, API designs, architecture proposals |
| `tool-announcement` | Tool, library, or framework releases |
| `github-issue` | Repo issues or PRs |
| `conversation-thread` | Multi-party discussion without a single thesis |
| `code-repository` | Repo whose implementation or history is the source |
| `court-opinion` | Judicial rulings, orders, memoranda |
| `news-article` | Journalism with byline and outlet |
| `official-statement` | Single-organization public statement or advisory (not a formal report) |
| `commissioned-safety-review` | Institutional safety review produced under a commissioning mandate (LHC) |
| `meta-analysis` | Published evidence synthesis or pooled analysis of literature/cohorts (eggs) |
| `advisory-committee-report` | Expert committee advisory science report preceding binding policy (eggs) |
| `guideline-report` | Binding federal or equivalent policy guideline document (eggs) |
| `government-report` | Multilateral or state investigative/policy report (COVID institutional cluster) |
| `intelligence-assessment` | Declassified intelligence-community analytic product (COVID) |
| `open-letter` | Collective expert appeal, not an institutional verdict (COVID) |

If ingestion's closer reading disagrees with capture-time `genre`, correct the snapshot in place before writing the ingest report.

## Capture fidelity

| Value | Meaning |
|---|---|
| `full-verbatim-md` | This markdown file is the authoritative verbatim capture (typical: public-domain court opinions converted in full) |
| `extraction-layer` | A sibling artifact (usually `.pdf`) is authoritative; this file quotes abstract/load-bearing passages and paraphrases the rest |
| `partial-extraction` | Like extraction-layer, but substantial regions were deliberately not read — see `capture_note` for which sections |

When `capture_fidelity` is `extraction-layer` or `partial-extraction`, set `authoritative_artifact` to the repo-relative path of the sibling verbatim file (e.g. `kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.pdf`).

## Boundaries

- Do not add commentary, claims, or relevance analysis to the snapshot.
- Do not use genre labels as `type:` values.