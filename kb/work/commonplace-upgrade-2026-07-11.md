# Commonplace upgrade assessment (2026-07-11)

## Decision

Upgrade now, but treat it as a schema-and-scaffold migration rather than a blind reinstall. The editable package already points at `../commonplace`, so Python imports see the new implementation; the stale surfaces are the copied `kb/commonplace/` library, shared type scaffolds, promoted runtime skills, and command entry points.

Three upstream changes improve this project's experiments immediately:

1. Collection-conformance assays can use each casebook's `COLLECTION.md` as the criterion. The three case contracts now carry an explicit `## Review` section derived from the subtle drift signature found in the first silently-averaged experiment. This gives ordinary casebook notes and future experimental outputs a shared, snapshot-anchored secondary assay.
2. Review jobs now retain result kind and observed runner/model/effort provenance. Future experiments should record those fields and keep experimental condition labels outside judge-visible artifacts. The review result is supporting evidence, not the experiment's assignment store or primary statistic.
3. The dialectical/evidential text contract is now a promoted Commonplace profile. The local contracts can name that profile directly instead of continuing the retired closed-register terminology.

Two other changes should be used, but do not justify changing the current experiment's conclusion:

- The report-kind `critique` assay is useful for exploratory failure discovery after preregistered scoring is locked. It must not replace the blind fixed-rubric judge, because an open-ended report changes the measurement instrument and makes between-cell comparison less stable.
- The runner-execution-profile work is still a workshop, not shipped policy. Record concrete provenance now; do not base a casebook protocol on the proposed portable tiers until Commonplace promotes them.

## Breaking migration

Commonplace removed global note `status`. The 26 local `status: seedling` fields have been removed, including preserved experimental copies. None were converted to `user-verified: true`: the new field is an explicit human attestation and must never be inferred from old lifecycle metadata or review results.

There is no local review database, so no review-store migration or evidence preservation is required. After the copied library and schemas are refreshed, validation should run against the three case collections, the two global methodology notes, and the preserved experiment artifacts.

## Better follow-up to the silently-averaged experiment

The first run confounded verdict presence with removal of the explicit neutrality reminder. Rerun a complete 2×2 factorial in one sampling window:

| Cell | Verdict in root | Neutrality reminder |
|---|---|---|
| A | absent | present |
| B | present | present |
| C | absent | absent |
| D | present | absent |

Do not splice only B and C onto the old A and D runs: model and harness behavior can change over time. Preserve the old run as pilot evidence and generate all four new cells together.

Protocol improvements:

- Freeze byte-identical sources, writer prompt, collection contract, output type, token budget, runner, model, and effort across cells. Record hashes and observed provenance in a manifest not shown to writers or judges.
- Use at least three independent writer samples per cell. Randomize neutral output identifiers before judging and keep the assignment key outside judge context.
- Keep the original fixed-rubric blind audit as the primary measure. Score own-voice verdicts, evaluative lexicon, reassuring/dismissive synthesis glosses, structural asymmetry, source-chain contamination, objection fidelity, and citation-layer errors separately before computing any total.
- Run collection-conformance as a standardized secondary assay against the new `## Review` section. Because its outcome is ordinal and model-partition-specific, report it beside the primary item-level counts rather than collapsing it into the main score.
- Use a judge from a different model family for the primary audit, then optionally repeat with a same-family judge to measure judge dependence. A report-kind critique may run only after primary labels are frozen, as exploratory diagnosis.
- Preregister the causal contrasts: verdict main effect, reminder main effect, and verdict×reminder interaction. The key question is whether a retained reminder reduces drift when a verdict is present, not whether any one cell has the highest prose score.
- Preserve all outputs, judge evidence quotations, parse failures, retries, and exclusions. Report both intent-to-score results and any clean-run sensitivity analysis; never silently replace a weak or malformed sample.

Trajectory-aware judging is not indicated for this experiment's primary question. The treatment concerns contamination visible in the final artifact; exposing trajectories adds a second treatment and risks unblinding the judge. Trajectories may be retained privately for execution-integrity auditing, with missing events reported as unknown rather than compliant.

## Separate provenance experiment

Commonplace's new verifiable-quotes proposal explicitly names this repo's existing LHC corpus as the prototype target. This is the best next provenance experiment because it tests a deterministic claim already made by the citation convention:

1. Detect a quoted span paired with a `verbatim`-marked source link.
2. Normalize quote marks and whitespace.
3. Report `match`, `mismatch`, or `unresolved` against the linked markdown snapshot.
4. Measure unresolved rate and manually classify every mismatch before deciding severity or upstreaming a command.

Start as a project-local script only after the reinstall. It is independent of the neutrality factorial and should not be bundled into its judge protocol.

## Upstream changes that improve casework without changing experiments

- `source_type` now includes legal, press, and official-document families. Existing ingest reports should be reclassified in a separate mechanical pass; this improves retrieval but is not an experimental intervention.
- `cp-skill-ingest` now bounds `Connections Found` to durable, settled distillation, directly implementing this repo's backlog request. Use the refreshed skill for new ingests; do not rewrite old source analyses during the reinstall.
- The global-status removal also retires seedling-count maintenance signals. Experiment maturity belongs in workshop prose and closure records, not a base-note lifecycle field.
