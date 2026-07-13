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

Epistack casebook sources share **tracked project-local types** owned by `kb/lhc/sources/types/` (see that collection's `COLLECTION.md`). From this directory, reference them with:

| type | file-relative path (from a note in this directory) | use for |
|---|---|---|
| `epistack-snapshot` | `../../lhc/sources/types/epistack-snapshot.md` | external source captures with typed genre and capture fidelity |
| `epistack-ingest-report` | `../../lhc/sources/types/epistack-ingest-report.md` | ingest analysis; COVID institutional cluster may carry a typed `standing` block |
| `source-review` | `../../sources/types/source-review.md` | structured extraction + relevance review (shipped scaffold, if used) |
| `text` (implicit) | no frontmatter | raw captures awaiting classification |

## The `standing` block (COVID institutional cluster)

COVID ingest reports in the institutional and paper cluster carry a `standing` block validated by `epistack-ingest-report.schema.yaml`. It is a **collection-local experiment** piloted here under the backlog protocol (build local → prove on a worked case → log the upstream ask); LHC and eggs omit `standing` unless a future worked case proves it load-bearing.

**What it is for.** `source_type` records the genre; it cannot tell a reader that a mission's site access was negotiated with the state under investigation, or that an assessment's confidence levels are element-by-element votes. That material used to sit scattered in Classification and Limitations prose, where nothing could find it and nothing checked it. The block gives it a fixed home.

**The constraint that governs it — read this before writing one.** The block records the *material* from which a reader could build a weighting. It never records a weighting. Authority in a live controversy is domain-indexed and claim-relative (ODNI is authoritative about what the intelligence community concluded, not about coronavirus phylogenetics), and in this case the authority ranking is *itself* what the parties are fighting over. A KB-voice credibility ordering across those parties would pre-decide the case. So every field below is descriptive and defensible from the document; where parties dispute each other's standing, that dispute belongs in `../notes/` as a sub-question, attributed to whoever holds it.

The operative test for any value: **it must be defensible from the document itself.** If a value can only be justified by an argument about how much the source should be believed, it is the wrong value.

| field | records | allowed values |
|---|---|---|
| `evidential_role` | distance from the evidence — not quality | `primary-evidence`, `synthesis`, `commentary`, `adjudicative`, `relay`; combine with ` + ` when a document genuinely does two (WHO-China both gathered evidence and ranked pathways) |
| `review_process` | what filter the document passed | `peer-reviewed`, `editorial`, `internal`, `none` (name the venue) |
| `mandate` | under what authority and remit it was produced | prose, or `none` for authors writing in their own capacity |
| `evidentiary_access` | what data, sites, or records the authors could and could not reach — **including access negotiated or denied, and access a reader cannot check** | prose |
| `disclosed_interests` | funding, affiliation, advocacy commitments, stated conflicts | prose, or `unknown` |
| `uncertainty_convention` | how the document expresses confidence | prose (IC confidence levels, statistical CIs, qualitative ranking, hedged prose, `none`) |
| `independence` | shared cohorts, shared authorship, derivation from another captured source, or being the same product twice | prose |

**`unknown` is a real value and must not be guessed.** An unmarked gap is worse than a declared one. But note the defect this pilot surfaced and did not fix: `unknown` currently conflates "the document discloses nothing" with "our ingest did not record it." Four of the ten blocks here say `disclosed_interests: unknown` for journal papers that almost certainly carry ICMJE disclosures — that is a fact about our capture, not about the source. Splitting the value into `not-disclosed-in-document` versus `not-captured` is the obvious repair; see `kb/work/post-commonplace-upgrade/track-b/source-type-inventory.md`.

## What does NOT belong here

- The casebook itself (position maps, attributed claims) → `../notes/`
- Material for the black-hole or egg/cholesterol cases → their own case namespace (`kb/lhc/sources/`, `kb/eggs/sources/`)
- Transferable claims about KB methodology → global `kb/notes/`
- Descriptions of the Commonplace system → `kb/commonplace/reference/` (read-only mirror)
- Procedures and how-to guidance → global `kb/instructions/`
- Work-in-progress on a source → `kb/work/`
- Generated reports → `kb/reports/`
