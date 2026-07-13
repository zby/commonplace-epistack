# epistack-casebooks Knowledge Base

Agent-operated epistemic casebooks — a Commonplace-built entry for the FLF Epistemic Case Study Competition, turning messy sources into source-grounded, typed, reviewable notes that expose contestation without adjudicating it.

## KB Goals and Scope

### Purpose

This KB supports building three case studies — LHC/black-hole-creation fears, COVID-19 origins, and egg/cholesterol nutrition — into casebooks that map what is known, what is contested, what depends on what, and where the gaps are, for each case. It accumulates captured source material and dialectical/evidential notes so that agents (and eventually competition reviewers) can inspect the state of a public controversy without the KB itself taking a side. It also accumulates transferable KB-methodology theory that this casework surfaces, for eventual upstreaming to the Commonplace framework via the backlog protocol (see `backlog-to-commonplace.md`).

### Scope

Three case namespaces (`kb/lhc/`, `kb/covid/`, `kb/eggs/`), each holding captured sources and a dialectical casebook for one public controversy, plus transferable KB-methodology theory this casework surfaces.

In scope:

- Captured source material (papers, articles, official statements, forum threads) for the three cases, under each case's `sources/`
- Stance-neutral casebook notes mapping positions, attribution, and sourcing for each case, under each case's `notes/`
- Transferable KB-methodology insights this casework surfaces (register/type/link design, provenance patterns) — these go in the global `kb/notes/`, `kb/reference/`, `kb/instructions/`, not into a case namespace
- The backlog protocol connecting this repo's casework back to the Commonplace framework repo

Out of scope:

- Adjudicating which position in a case is correct — that is a downstream, separately labeled activity this project does not undertake in-repo
- Application content unrelated to the three named cases
- Framework code or shipped-Commonplace edits — those belong upstream in `../commonplace`, never in this repo's `kb/commonplace/` mirror
- Raw logs without analysis (use `kb/log.md`)

### Quality bar

For case `sources/`: faithful capture plus a clear ingest analysis — same bar as Commonplace's own `kb/sources/` (see each case's `sources/COLLECTION.md`).

For case `notes/` (the casebook itself): a note earns its place when it faithfully represents the state of contestation on a sub-question, with every position sourced and attributed to the party that holds it — not when it settles which position is true. See each case's `notes/COLLECTION.md` for the full contract (title convention, attribution requirement, maintenance semantics).

For global `kb/notes/`, `kb/reference/`, `kb/instructions/`: same bar as upstream Commonplace — a design insight is worth a note when it changes how someone would build or operate a KB; pattern-recording without explanation belongs in a log entry.

## Vocabulary

Terms needed to understand the project's structure and everyday operations, alphabetical. Each links its full definition.

- **Backlog protocol** — the one-directional channel from this repo's casework to the Commonplace framework repo: build local-first, prove on a worked case, then log the upstream need. See `backlog-to-commonplace.md`.
- **Case namespace** — one of `kb/lhc/`, `kb/covid/`, `kb/eggs/`, each holding one controversy's `sources/` and `notes/` collections, isolated from the others and from the global `kb/` collections.
- **Casebook** — the `notes/` collection inside a case namespace: a dialectical/evidential map of a controversy's positions, not a set of first-person claims. Quality bar and conventions are set per-case in that collection's `COLLECTION.md`.

## Kickoff briefing

Read this before doing casework.

**Goal and non-goal.** The goal is to map contestation for each case: what is known, what is contested, who asserts what on what basis, what depends on what, and where the gaps are. The explicit non-goal is adjudicating which position is true — a casebook note earns its place by faithfully representing the state of a debate, not by resolving it. Truth-adjudication, if it ever happens, is a separate, clearly labeled downstream activity this repo does not undertake as part of casebook-writing.

**Commonplace is a read-only mirror here.** This repo editable-installs the `llm-commonplace` package from `../commonplace` (see the root `pyproject.toml`/venv), so framework changes made in that checkout are live here without reinstalling. `kb/commonplace/` in this repo is the *shipped* copy of the framework's own notes/reference/instructions — **never edit anything under `kb/commonplace/`**. If it looks wrong or incomplete, that's either a stale scaffold (rerun `commonplace-init` after the upstream package changes) or a genuine framework gap — which goes through the backlog, not a direct edit.

**Backlog protocol.** When casework reveals a framework gap (missing type, validator gap, instruction gap, review-gate gap, or a transferable methodology insight), build a local version first — collection-local types/conventions inside this repo — prove it on a worked case, then log the upstream need in `backlog-to-commonplace.md` at the repo root, classified as one of: bug / type gap / instruction gap / validator gap / review-gate gap / methodology note. This repo never edits its `kb/commonplace/` mirror directly.

**The three case namespaces:**

- `kb/lhc/` — the LHC/black-hole-creation-fears case: public fears that the Large Hadron Collider could create a Earth-destroying black hole (or other catastrophic remnant), and the safety-review response to those fears.
- `kb/covid/` — the COVID-19 origins case: the lab-leak-vs-zoonotic-spillover controversy over SARS-CoV-2's origin.
- `kb/eggs/` — the egg/cholesterol nutrition case: the smaller, ChatGPT-suggested case on dietary cholesterol and egg consumption's contested relationship to cardiovascular risk.

Each has its own `sources/` (captured material) and `notes/` (the casebook) collection, each with its own `COLLECTION.md`.

**Status as of this writing (2026-07-12).** All three cases have been sourced and mapped, and the repo has been migrated onto the current Commonplace release. LHC has full coverage (9 sources, 6 casebook notes + root); COVID (10 sources, 4 notes) and eggs (8 sources, 4 notes + root) are mapped but COVID has the most room to grow relative to its richness. Both queued first experiments have run and are logged in `backlog-to-commonplace.md`: the provenance/source-span test produced the three-part citation convention now in each case's `notes/COLLECTION.md`, and the silently-averaged experiment (`kb/work/silently-averaged-experiment/`) returned "drift confirmed, in a refined form" (register drift, not verdict-copying).

**Rebuild complete (2026-07-13).** All three casebooks were rebuilt from retained sources on the current Commonplace surface: 26 snapshots with typed `genre` and capture fidelity via tracked local types at `kb/lhc/sources/types/` (`epistack-snapshot`, `epistack-ingest-report`), 26 fresh ingests, 14 casebook notes (6 LHC, 4 eggs, 4 COVID). Corpus gates: `commonplace-validate` 0 failures on all six case collections; `commonplace-verify-quotes` 116 match / 0 mismatch; collection-conformance review 7 PASS / 7 WARN / 0 FAIL (down from first-build 14/14 WARN); review freshness demonstrated on `kb/reports/commonplace-store.sqlite`. Historical evidence: first build at git parent `3bd4b4d^`; rebuild workshop record at `kb/work/rebuild-from-scratch/README.md`; superseded upgrade workshop archived at `kb/work/post-commonplace-upgrade/ARCHIVED.md`.

**Environment.** The Commonplace tooling (`kb/commonplace/`, `kb/types/`, the `commonplace-*` CLI, `cp-skill-*`) is gitignored and regenerable — a freshly cloned container has none of it until `../commonplace` is present and init is rerun. **Check before concluding you are blocked**: `command -v commonplace-validate` and `ls kb/types/` settle it in one call. When the tooling is present, validation, the review system, and the shipped type/enum surface are all available.

## Using the KB

The knowledge base lives in `kb/`. Search it when the user asks about decisions, reasoning, design rationale, or project knowledge.

### Collection Routing

Collections are `kb/` subtrees with a local `COLLECTION.md`. Read the target collection's `COLLECTION.md` before writing or connecting artifacts there.

| Path | Role | Use when |
|---|---|---|
| `kb/notes/` | user theoretical register | Writing transferable claims, mechanisms, definitions, synthesis, and project-specific theory. |
| `kb/reference/` | user descriptive register | Describing the current system, architecture, interfaces, decisions, and operational surface. |
| `kb/instructions/` | user prescriptive register | Writing project-specific procedures, skills, operational rules, and how-to guidance. |
| `kb/sources/` | user source material | Storing external snapshots, ingests, and source reviews not tied to a specific case (rare — case sources normally go under the case namespace instead). |
| `kb/lhc/sources/`, `kb/covid/sources/`, `kb/eggs/sources/` | case source material | Capturing external sources for the black-hole, lab-leak, or egg/cholesterol case. Read that directory's `COLLECTION.md` first. |
| `kb/lhc/notes/`, `kb/covid/notes/`, `kb/eggs/notes/` | case casebook (dialectical/evidential contract) | Writing or updating the stance-neutral position map for that case. Read that directory's `COLLECTION.md` first — its contract differs from `kb/notes/`. |
| `kb/work/` | user workshop layer | Holding in-flight investigations, drafts, migration plans, and temporary work that should eventually close or promote durable artifacts. |
| `kb/commonplace/notes/` | shipped methodology library | Reading Commonplace theory and examples without mixing them into the user's own notes. |
| `kb/commonplace/reference/` | shipped Commonplace docs | Looking up Commonplace architecture, commands, type system, and ADRs. |
| `kb/commonplace/instructions/` | shipped Commonplace procedures | Reading framework procedures and promoted `cp-skill-*` skill bodies. |
| `kb/commonplace/` | namespace, not a collection | Locating shipped library collections; do not treat the namespace itself as governed content. |
| `kb/types/` | global type surface, not a collection | Looking up shared type specs used by both user and shipped collections. |

### Navigation

For the full model, read `kb/commonplace/reference/navigation.md`. In short: use `rg` for cheap lexical search, scan titles and descriptions in curated indexes and scoped `rg` listings before opening full files, and follow authored links when local context makes the relationship useful.

Entry points:

- `kb/work/rebuild-from-scratch/README.md` — **the current next-work entry point.** From-scratch casebook rebuild (Phases 0–2 complete; Phase 3 casebook rebuild). Execution authority: `kb/work/rebuild-from-scratch/plan.md`.
- Each case's `notes/COLLECTION.md` — the dialectical contract governing that casebook, including the `## Review` section used as its collection-conformance gate
- `kb/commonplace/reference/README.md` — shipped Commonplace documentation entry point

(There is deliberately no `kb/reference/README.md`: this project's `kb/reference/` collection is currently empty of notes. The shipped `AGENTS.md.template` advertises that path by default — do not go looking for it.)

<!-- Add curated tag READMEs here as they emerge. When 5+ related notes accumulate under a tag, create `kb/notes/<tag>-README.md` (type `kb/types/tag-readme.md`): an orientation paragraph plus selective picks with context phrases. It may declare validator-enforced marks — `complete: true` (links every tagged note) or `covered_by: [children]` (every tagged note carries a listed child tag); see `kb/types/tag-readme.md`. -->

<!-- If this project also vendors the full Commonplace research KB as a read-only reference (see Commonplace INSTALL.md, "Reader install"), add its entry point here, e.g.:
- `commonplace/kb/notes/tags-README.md` — vendored Commonplace research KB (read-only): agent context engineering, memory, deploy-time learning
-->

```bash
# Find notes by description
rg "^description:" kb/notes/ kb/reference/ kb/instructions/ kb/commonplace/notes/ kb/commonplace/reference/ kb/commonplace/instructions/ --glob "*.md"

# Find notes by type (types are path-valued)
rg "^type: kb/types/note.md" kb/notes/ kb/reference/ kb/instructions/ kb/commonplace/notes/ kb/commonplace/reference/ kb/commonplace/instructions/ --glob "*.md"

# Find notes by tag
rg "^tags:.*my-tag" kb/notes/ kb/reference/ kb/instructions/ kb/commonplace/notes/ kb/commonplace/reference/ kb/commonplace/instructions/ --glob "*.md"
```

### Skills

The `cp-skill-*` family (`cp-skill-write`, `cp-skill-validate`, `cp-skill-connect`, etc.) is available in this agent runtime. If a Commonplace skill is unexpectedly unavailable, use `cp-skill-health-check` to diagnose the installation.

### Commands

The `llm-commonplace` package provides `commonplace-*` CLI commands for validation, snapshots, note operations, and the review system. For the full reference, read [kb/commonplace/reference/commands.md](./kb/commonplace/reference/commands.md).

Call `commonplace-*` commands by bare name — direnv puts the project venv command directory (`.venv/bin`) on `PATH` when you `cd` into this project (run `direnv allow` once if not already done); do not prepend venv paths or wrap in `uv run`.

For review work (single-note review, triage, ack, or sweep), read `kb/commonplace/reference/README-REVIEW-SYSTEM.md`.
For fixing review warnings, read `kb/commonplace/instructions/FIX-SYSTEM.md`.
