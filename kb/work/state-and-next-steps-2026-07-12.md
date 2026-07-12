# Project state and next steps (2026-07-12)

A workshop note taking stock of where the casebooks stand and what to do next. Supersedes the "scaffold-only" framing still printed in `AGENTS.md`'s "Status as of this writing" paragraph, which this pass also corrects.

## Where the project actually is

The "scaffold-only rebuild, no case research done" status in `AGENTS.md` is stale. Across five commits (`9001a7e` → `8cc7263`) all three cases have been sourced and mapped, the first two experiments have run and been logged to the backlog, and the repo has been migrated onto the current Commonplace release. Concretely:

- **LHC (black-hole) case — most complete.** 9 sources captured (CERN overview, LSAG review, Giddings–Mangano ×2, Plaga, Ord–Hillerbrand–Sandberg, the Cosmic Log press piece, and both *Sancho v. DOE* court documents), each with an `.ingest.md`. 6 casebook notes + root: the stable-micro-black-hole root, the strangelet branch, the LSAG cosmic-ray dependency chain, the Ord–Hillerbrand–Sandberg reliability critique, the Plaga/G–M metastable dispute, and the Wagner/Sancho lawsuit disposition. This case has effectively full coverage of its known contestation.
- **COVID origins case — least developed relative to its richness.** 10 sources captured (Andersen "Proximal Origin", Pekar, Worobey, WHO-China, SAGO, ODNI 2021 + 2023, Bloom letter, Segreto–Deigin, Wade). 4 notes: the zoonotic-vs-lab root, the furin-cleavage-site contested joint, the Huanan-market epicenter joint, and the institutional-assessments-disagree note. **Coverage gaps** (see below) are largest here.
- **Eggs/cholesterol case — appropriately scoped for a "smaller" case.** 8 sources (Zhong JAMA, Rong, Drouin-Chartier, Barnard, DGAC 2015, the 2015–2020 Guidelines, Carson/AHA advisory). 4 notes + root: the root, the 2015 guideline-reversal note, the Zhong-vs-null meta-analysis dispute, and the diabetic-subgroup contested joint.
- **Global methodology.** Two transferable notes in `kb/notes/`: `citation-granularity-is-capped-by-capture-fidelity.md` (provenance-experiment result) and `a-verdict-in-context-produces-register-drift-not-verdict-copying.md` (silently-averaged result). The backlog carries five logged upstream signals.
- **Experiments.** Both queued experiments have run. The provenance/source-span test produced the three-part citation convention now in every case's `notes/COLLECTION.md`. The silently-averaged experiment (`kb/work/silently-averaged-experiment/`) returned "drift confirmed, in a refined form" — register drift, not verdict-copying; blind judge separated conditions 9.5/9.0 (control) vs 7.5/7.0 (treatment).
- **Commonplace migration.** The 2026-07-11 upgrade (`kb/work/commonplace-upgrade-2026-07-11.md`) was largely executed: global `status:` fields removed (0 remain outside the mirror), each case contract gained an explicit `## Review` section encoding the drift signature, and the contracts name the dialectical/evidential profile.

## Environment constraint for this session

This fresh container has **no Commonplace tooling**: `../commonplace` is not checked out, there is no root `pyproject.toml`/`.venv`, and `kb/commonplace/`, `kb/types/`, and the `cp-skill-*` skills are all gitignored and absent. So in this container, `commonplace-validate`, the review CLI, and the shipped type/enum definitions cannot be consulted or run. Any step that needs to read the shipped `source_type` enum, run validation, or drive a review job is **blocked on environment setup** (init from a present `../commonplace`) and should not be done blind here.

## Next steps, prioritized

### 1. Correct the stale status briefing (done in this pass)
`AGENTS.md`'s "Status as of this writing" paragraph tells every future agent the project is an empty scaffold — actively misleading. Updated to reflect the sourced-and-mapped reality and point here. Also cleared the stale "runs in flight" header on the silently-averaged README, whose Results section has been complete since 2026-07-09.

### 2. Deepen the COVID casebook (highest-value content work)
COVID is the richest controversy and the thinnest map. Sourced-but-unmapped contestation that warrants its own notes:
- **The lab-associated-incident circumstantial case as a positioned note** — currently the lab-origin side appears mainly as the counter-voice inside the furin-site and assessments notes. Segreto–Deigin and Wade are captured and support a dedicated note on the WIV-proximity / gain-of-function-research / early-sequence-suppression argument cluster, attributed to its holders.
- **Evidence-independence / correlated-analyses joint** — the COVID contract explicitly flags that "three independent analyses reusing the same Huanan-market metagenomic dataset" is an independence hazard. No note yet maps this. It is the case's sharpest test of the `correlated-with`/`independent-of` distinction the link-grammar sections keep provisional.
- Confirm whether the Pekar two-introductions phylogenetic argument is fully mapped or only referenced; if only referenced, it deserves parity with the furin-site joint.

### 3. `source_type` reclassification pass — deferred until tooling is present
The upgrade note calls for a mechanical pass reclassifying nearest-fit ingests (still 3 `conceptual-essay`, 1 `conversation-thread`, 8 `official-statement`) onto the new legal/press/official/intelligence families. **Do not do this blind**: the valid enum values live in the absent `kb/types`/`kb/commonplace` mirror. Run it after a real init, so each new value is validated rather than guessed. This is bookkeeping that improves retrieval, not casework.

### 4. Better silently-averaged follow-up — scope decision needed from the user
The upgrade note specifies a full 2×2 factorial (verdict × neutrality-reminder, ≥3 writers/cell, cross-family blind judge, preregistered contrasts) to disentangle the confound in the pilot. This is a real multi-agent experiment with meaningful token cost; it should be launched deliberately with the user's go-ahead on scale, not started as a side effect of a planning pass.

### 5. Provenance verifiable-quotes script — deferred until tooling is present
The upgrade note proposes a project-local script that re-checks `verbatim`-marked quotes against their snapshots (`match`/`mismatch`/`unresolved`). Independent of the factorial. Needs the installed package and the snapshots' canonical form; sequence it after init.

## Recommended immediate action
Steps 1 (done here) and 2 are the parts that need no tooling and move the casebooks forward. Steps 3 and 5 are gated on `../commonplace` being present; step 4 is gated on a user decision about experiment scale. If asked to "keep going" without further tooling setup, deepen the COVID casebook (step 2) next.
