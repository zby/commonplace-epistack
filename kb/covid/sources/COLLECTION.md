# Writing conventions for kb/covid/sources/ (descriptive register)

## Register and fidelity

Descriptive register: captured external sources for the COVID-19 origins case — the lab-leak-vs-zoonotic-spillover controversy over SARS-CoV-2's origin. Expected material: peer-reviewed origin-tracing papers (e.g. on furin cleavage sites, market-sample phylogenetics), WHO and intelligence-community assessments, congressional testimony and hearing transcripts, investigative journalism, and public statements from named parties on either side (e.g. Rootclaim, DRASTIC, individual virologists) — and their ingest analyses. Sources are stamped, not authored — the quality goal is **faithful capture** plus **clear ingest analysis**. This collection follows the same conventions as Commonplace's own `kb/sources/` (see `../../commonplace/kb/sources/COLLECTION.md`); this file restates them for the lab-leak case so the contract is legible without cross-referencing the mirror.

Two roles, two shapes — don't blur capture and analysis in the same file:

- **Snapshots** preserve source content as captured. Don't edit, summarise, or annotate them. Trim only what the capture tool grabbed by accident (navigation chrome, ad markup) and note the trim in capture metadata.
- **Ingest reports** classify the source, summarise load-bearing claims, and propose connections into the rest of the KB. They live next to the snapshot as `<name>.ingest.md`.

## Title and description conventions

**Snapshots** — derive from the source: article slug, repo + issue number, paper title slug, hearing/transcript identifier. Capture tooling normally sets this; manual snapshots follow the same pattern.

**Ingest reports and source reviews** — same basename as the snapshot for ingest reports (with `.ingest.md` suffix). For source reviews, use a slug for the source title or central claim.

**Description** (in ingest reports and source reviews) — name what the source says and where it lands, not just the source title.

## How to add a source

```bash
# URL → snapshot + ingest in one go
cp-skill-ingest https://example.com/some-article

# Or snapshot first, ingest later
cp-skill-snapshot-web https://example.com/some-article
cp-skill-ingest kb/covid/sources/some-article.md
```

The ingest skill picks the snapshot backend by URL (GitHub API for issues/PRs, X SDK for tweets, WebFetch for everything else).

## Outbound links

**Snapshots are immutable.** Don't add, edit, or annotate after capture — whatever links the original content carried stay as captured, and we never author new ones into a snapshot. Running connect on a snapshot still works (connect never mutates its target) and is useful: the report's authoring signal is reverse-edge — which casebook notes (in `../notes/`) should add `evidence` or `derived-from` links pointing at this snapshot.

**Ingest reports and source reviews** carry the active outbound surface — the analysis cites where the source lands in the rest of the KB. Inline for strongest commitment, with a connective word that fits (e.g. `as in [title](path)`); footer for labelled — `- [title](path) — label: context phrase`.

Scan `../notes/` (this case's casebook) and the global `kb/notes/`, `kb/reference/` for link targets. Case namespaces are isolated from each other — do not link into `kb/lhc/` or `kb/eggs/`. Do not link into `kb/work/` (workshop layer) or `kb/instructions/` (executing readers don't follow source links).

**Labels (apply to ingest reports and source reviews; the snapshot itself is never the link author):**

| label | destinations | reader-need |
|---|---|---|
| `evidence` | `../notes/`, global `kb/notes/` | this source corroborates a claim |
| `derived-from` | `../notes/`, global `kb/notes/` | this claim was abstracted from this source |
| `rationale` | `../notes/`, global `kb/notes/` | this design or rule rests on this claim |
| `compares-with` | other sources in this case | this source covers a similar/parallel angle |
| `defined-in` | global `kb/notes/definitions/` | reader may not know the term |
| `see-also` | any | adjacent companion; use sparingly |

## Types

This case does not define its own source types — it reuses the global `kb/sources/types/` collection shipped by `commonplace-init`, referenced with file-relative paths so all three cases stay consistent instead of each carrying its own copy:

| type | file-relative path (from a note in this directory) | use for |
|---|---|---|
| `snapshot` | `../../sources/types/snapshot.md` | verbatim external source captures |
| `ingest-report` | `../../sources/types/ingest-report.md` | analysis of how a snapshot fits the KB |
| `source-review` | `../../sources/types/source-review.md` | structured extraction + relevance review |
| `text` (implicit) | no frontmatter | raw captures awaiting classification |

## What does NOT belong here

- The casebook itself (position maps, attributed claims) → `../notes/`
- Material for the black-hole or egg/cholesterol cases → their own case namespace (`kb/lhc/sources/`, `kb/eggs/sources/`)
- Transferable claims about KB methodology → global `kb/notes/`
- Descriptions of the Commonplace system → `kb/commonplace/reference/` (read-only mirror)
- Procedures and how-to guidance → global `kb/instructions/`
- Work-in-progress on a source → `kb/work/`
- Generated reports → `kb/reports/`
