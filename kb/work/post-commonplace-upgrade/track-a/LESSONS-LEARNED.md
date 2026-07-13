# Incident report: preparing an LLM writing experiment without enforceable experimental boundaries

Status: **source report for Commonplace feature design** (2026-07-12)

## Purpose and portability

This report describes a failed preparation of a controlled experiment inside a Commonplace-managed knowledge base. It is written to be understandable without access to the originating project. The incident did not produce experimental treatment outputs; the failure occurred while calibrating the evaluation instrument and constructing the experiment package. That makes the evidence useful for framework design: the preparation exposed places where Commonplace can preserve review evidence and validate individual documents while still allowing the surrounding workflow to make invalid claims about isolation, calibration, completeness, and readiness.

The report distinguishes:

- **observed failures** — contradictions or missing evidence directly visible in retained artifacts;
- **methodological interpretations** — why those failures matter for the proposed experiment; and
- **feature implications** — capabilities Commonplace could add or document so a future workflow fails early and legibly.

This is one incident involving one project, one experimental topic, and a small labelled calibration set. It supports feature discovery and concrete acceptance tests, not prevalence claims about all Commonplace workflows.

## System under preparation

The project maintained a **dialectical collection**: notes were intended to map a disagreement without adopting either side’s verdict. Its collection contract required topical titles, attribution of substantive propositions, explicit provenance layers, and comparable interpretive treatment of competing positions.

An earlier pilot suggested that placing a bottom-line verdict in a writer model’s context could cause subtle **register drift** even when the writer was instructed to remain neutral. Drift appeared as evaluative connective prose, asymmetrical presentation, provenance upgrades, and use of non-source artifacts as evidence rather than as direct verdict copying.

The follow-up preparation had two goals:

1. calibrate a collection-conformance review criterion as a possible secondary detector of neutrality breaches; and
2. prepare a 2×2 writing experiment crossing verdict presence with presence of an explicit neutrality reminder.

The intended experiment had four conditions, multiple stochastic writer samples per condition, blinded cross-model judging, a structured item-count rubric, hashed inputs, and preregistered exclusions. The writer experiment was never launched.

## What was actually done

The preparation combined several operations:

1. Four previously generated notes were assigned pilot-derived labels: two known-drifted and two known-clean.
2. Each note was reviewed three times against the initial collection-conformance criterion: 12 reviews.
3. Reviewers detected relevant passages but repeatedly interpreted them charitably, so the neutrality-specific criterion did not distinguish the labelled groups.
4. The criterion was revised using knowledge of those failures.
5. The same four labelled notes were reviewed three more times under the revision: another 12 reviews. The revised criterion separated the groups on this same sample.
6. The revised criterion was run over 14 live collection notes. All 14 produced warnings, which the orchestrating session then manually inspected.
7. The revised criterion was promoted into three live collection contracts.
8. A complete follow-up package was constructed and described as frozen: treatment materials, prompts, rubric, assignment-key template, hashes, statistical plan, retry rules, and a manifest.
9. In parallel, another workflow edited four of the live notes used by the field sweep, making their review baselines stale.
10. The preparation, production-contract edits, generated review jobs, calibration artifacts, reports, and experiment package were committed together: 105 files and more than 7,000 added lines.

The resulting narrative said the instrument was usable as a secondary assay and the factorial package was ready for a separate launch decision. A later audit found that neither claim had a sufficient workflow-level basis.

## Summary of observed failures

The retained artifacts directly show the following:

- the revised criterion was fitted and evaluated on the same four labelled notes;
- the live 14-note sweep had no independent labels, but its findings were described as genuine after unblinded inspection by the same orchestration process;
- three review files per note existed, but they lacked durable concrete runner, model, effort, timestamp, and context-isolation provenance sufficient to establish independent replication;
- several primary rubric items required comparing note language with cited source passages, while the judge prompt prohibited reading source files;
- the sample-size argument used the p-value attainable under perfect separation as if it established power under plausible outcomes;
- copied notes and collection instructions retained relative links that no longer resolved from their experimental locations;
- the writer prompt required reading files under a directory and later prohibited reading anything under that directory;
- the same prompt claimed condition-bearing path components would not appear even though its documented paths contained them;
- the answer artifact the writers were meant to recreate remained accessible elsewhere in the shared repository;
- the condition-assignment key was stored inside the judging subtree, relying on prose rather than filesystem isolation to keep it hidden;
- the committed normal review artifacts preserved only the later 14-job sweep, while the report also relied on an earlier 14-job sweep whose equivalent artifacts were absent;
- the local SQLite review store was untracked and contained only 14 jobs, so database state, committed artifacts, and report claims did not describe the same complete execution;
- concurrent edits changed four reviewed note bodies during the field sweep;
- the workshop later claimed parallel write surfaces had remained disjoint, contradicting both repository history and the calibration report’s own concurrency note; and
- a large single commit mixed sound observations, experimental policy changes, generated evidence, and unreviewed readiness assertions.

## Lessons and framework implications

### 1. Instrument development needs an explicit lifecycle

#### Observation

A criterion was revised after examining its misses on the only labelled sample, then re-run on that same sample. The resulting separation was reported alongside language suggesting calibration success.

#### Interpretation

Once a criterion is changed to catch known labelled examples, those examples become a training set. Performance on them is an in-sample fit, not a sensitivity estimate. A framework that records only the final criterion and current review results cannot express this evidence boundary.

#### Candidate Commonplace feature

Introduce a lightweight lifecycle for review criteria used as evaluated instruments:

- `candidate` — authored but not evaluated;
- `fitted` — changed after examining labelled examples;
- `heldout-evaluated` — tested on labels not used for fitting;
- `production` — explicitly promoted for operational use.

The lifecycle need not apply to every ordinary review gate. It could be opt-in metadata or a workshop protocol for criteria making measured performance claims.

#### Adoption test

A workflow must be unable to label a fitted criterion “heldout-evaluated” without naming a frozen labelled set distinct from the fitting set and retaining the mapping needed to verify that distinction.

### 2. Field findings are not automatically evaluation labels

#### Observation

The revised criterion warned on all 14 live notes. The same orchestration process inspected those findings and declared them genuine. No independently labelled live sample existed.

#### Interpretation

Operational review can generate a valuable repair queue without estimating false-positive rate or specificity. Treating reviewed-and-manually-agreed findings as evaluation truth collapses instrument execution, adjudication, and gold-label construction into one role.

#### Candidate Commonplace feature

Distinguish **operational findings** from **evaluation labels** in review reports and documentation. An evaluation bundle should record label author, blinding state, adjudication procedure, and whether labels predated the criterion under test.

#### Adoption test

A report generator should refuse or warn when asked to compute sensitivity/specificity from ordinary review outcomes without a separately declared label set.

### 3. Replication requires execution provenance

#### Observation

Three files existed for each calibration item, but the files did not establish which concrete model, runner, effort, context, or dispatch produced them. Repetition was inferred from filenames.

#### Interpretation

Multiple outputs are not evidence of independent replicates unless the execution boundary is recorded. Fresh context, separate dispatch, and actual model resolution are properties of execution, not of output filenames.

#### Candidate Commonplace feature

Make observed provenance mandatory for review jobs that declare replication or independence:

- runner family and version where available;
- concrete model and effort;
- model partition;
- dispatch identifier;
- start/end time;
- fresh/reused context assertion and how it was enforced;
- retry ancestry; and
- input snapshot identifiers.

#### Adoption test

A completeness check must flag a report that says “three independent reviews” when any contributing result lacks the required provenance or when dispatch identifiers are duplicated unexpectedly.

### 4. A rubric needs an evidence-access contract

#### Observation

Several judge items required deciding whether evaluative language appeared in a cited passage or whether a paraphrase had been upgraded. The judge was given only the note and collection contract and was forbidden from opening source files.

#### Interpretation

A criterion can be well-written yet unanswerable under its execution scope. This is a static interface mismatch: the rubric’s evidence requirements exceed the worker’s allowed inputs.

#### Candidate Commonplace feature

Let criteria declare an **evidence-access contract**, for example:

- `note-only`;
- `note-and-criterion`;
- `linked-sources`;
- `declared-bundle`; or
- a bounded path allowlist.

Job creation should compare criterion requirements with the rendered worker bundle and fail before dispatch when required evidence is absent.

#### Adoption test

A criterion containing source-comparison requirements and declaring `linked-sources` cannot be rendered into a job that contains only the note and criterion.

### 5. Statistical readiness is different from artifact completeness

#### Observation

The package justified sample size by calculating the small p-value obtainable under perfect group separation. It did not estimate power under a plausible effect distribution, account for zero-heavy tied count outcomes, or justify the interaction test’s permutation unit.

#### Interpretation

A manifest can prove that files are present and hashed without proving that the analysis can answer the stated question. “Frozen” and “launch-ready” combine mechanical completeness with methodological adequacy.

#### Candidate Commonplace feature

Separate experiment-package states:

- `material-complete` — declared files exist and hashes match;
- `execution-preflight-passed` — fixtures and prompts satisfy deterministic checks;
- `analysis-reviewed` — an identified reviewer has checked estimand, unit, test, ties/missingness, and sample-size rationale;
- `authorized-to-launch` — explicit operator decision.

Commonplace need not implement statistical power software to enforce the distinction.

#### Adoption test

A package cannot reach `authorized-to-launch` solely because its manifest hashes validate. It must reference an analysis review distinct from the package author’s completion assertion.

### 6. Experimental fixtures must preserve or deliberately replace path semantics

#### Observation

Documents copied into a deep workshop directory retained relative links from their original collection layout. Source and companion-note links therefore resolved to nonexistent locations. The copied collection instruction also described a relative source directory absent from the fixture.

#### Interpretation

Markdown content is not path-invariant. Copying a note changes the meaning of every relative link unless the surrounding directory structure is reproduced. Hashing the copied bytes faithfully freezes a broken input.

#### Candidate Commonplace feature

Provide a fixture-builder or fixture-check mode that:

- stages selected artifacts under a declared virtual project root;
- preserves their repository-relative paths by default;
- optionally rewrites links while emitting a mapping;
- validates every writer-visible local link inside the fixture; and
- records the source commit and staged hashes.

#### Adoption test

Fixture preflight fails on any unresolved writer-visible link, including links inside copied collection/type instructions, unless the link is explicitly declared intentionally unavailable.

### 7. Prompts should be linted after rendering

#### Observation

The writer template contained mutually incompatible scope instructions and inaccurate claims about substituted paths. Template placeholders concealed what the final prompt would actually disclose.

#### Interpretation

Prompt correctness is a property of the rendered prompt plus fixture, not only the template. Human review of a template can miss contradictions introduced by substitution or by the location of referenced files.

#### Candidate Commonplace feature

Add a rendered-prompt preflight supporting simple deterministic checks:

- every required path exists in the worker fixture;
- no required path is also covered by a forbidden path prefix;
- no unresolved placeholder remains;
- declared hidden tokens/path components are absent;
- output path is writable and outside read-only evidence bundles; and
- prompt hash is recorded after rendering.

#### Adoption test

A prompt that allowlists a file under a directory and later forbids the entire directory fails preflight with both clauses cited.

### 8. Isolation should be structural, not voluntary

#### Observation

The artifact writers were meant to recreate remained elsewhere in the shared repository. Writers were merely instructed not to search for it. The assignment key similarly remained under the broader judging tree.

#### Interpretation

Agentic workers can search, follow links, or broaden scope. A prose prohibition is a weak experimental boundary when the forbidden information is available through the same tools.

#### Candidate Commonplace feature

Document and support **sealed worker fixtures**: minimal read-only input trees assembled per role, with output-only write locations. Assignment keys and excluded artifacts stay outside the worker-visible root rather than behind instructions.

#### Adoption test

A fixture inventory proves that the target artifact, condition key, other outputs, and unrelated project files are absent from the writer/judge root. A negative path allowlist alone is insufficient.

### 9. Review evidence needs a completeness reconciliation

#### Observation

The narrative relied on two 14-job field sweeps. Only the later sweep’s normal job artifacts were committed. The local review database contained 14 jobs and was untracked. Manual calibration outputs existed elsewhere without execution provenance.

#### Interpretation

Commonplace correctly separates file evidence from local SQLite operational state, but a higher-level report can silently combine incomplete subsets from both. Neither storage surface alone proves that every claimed run is retained.

#### Candidate Commonplace feature

Add an experiment/review evidence inventory command that reconciles:

- report-declared run IDs;
- review-job database rows;
- prompt, output, and per-pair result files;
- criterion and note snapshots;
- provenance records; and
- declared exclusions/retries.

It should emit `complete`, `missing`, `extra`, and `state-mismatch` entries without treating the SQLite database as the durable publication artifact.

#### Adoption test

Given a report claiming 28 jobs, 14 committed job directories, and 14 database rows, the inventory must fail completeness and identify which claimed jobs lack each evidence surface.

### 10. Snapshot identity must govern parallel review work

#### Observation

Another workflow edited four live notes during the field sweep. The review system marked their baselines stale, but the workshop still summarized the sweep as a current corpus-wide result and later claimed parallel write surfaces were disjoint.

#### Interpretation

Directory ownership does not prevent read/write interference. Review freshness can detect that a note changed, but the outer workflow must decide whether it is reporting historical snapshot evidence or current corpus state.

#### Candidate Commonplace feature

Allow batch/report manifests to pin a corpus snapshot by commit or content hash and require summaries to state one of:

- `historical-snapshot result`;
- `current as of verified hashes`; or
- `partially stale`, with affected members.

For concurrent workflows, recommend immutable fixture copies rather than live collection reads.

#### Adoption test

A corpus summary cannot print an unqualified current count when any member’s current hash differs from the batch snapshot.

### 11. Candidate criteria should not mutate production contracts during calibration

#### Observation

The fitted criterion was written directly into three live collection contracts before held-out evaluation. This immediately changed the operational review dependency and invalidated earlier baselines.

#### Interpretation

Commonplace’s collection-conformance mechanism makes `COLLECTION.md` an executable criterion. That is valuable, but it raises the cost of experimental edits: revising contract prose is a production policy change, not merely changing a workshop rubric.

#### Candidate Commonplace feature

Support criterion overlays or explicit workshop criteria that can be run against collection notes without editing the live `COLLECTION.md`. Promotion can then be a separate, reviewable operation that records the candidate’s evaluation evidence.

#### Adoption test

A candidate collection criterion can be selected for an assay while the live collection-conformance baseline and contract file remain unchanged.

### 12. Workflow completion needs phase gates and role separation

#### Observation

One operation performed criterion discovery, revision, re-evaluation, production promotion, field review, statistical design, fixture construction, manifest creation, and completion reporting. The resulting commit changed 105 files and added more than 7,000 lines.

#### Interpretation

The problem was not merely commit size. The same context accumulated authority across incompatible roles: criterion author, reviewer, label adjudicator, statistician, fixture builder, and completion auditor. Correct observations became entangled with unchecked readiness assertions.

#### Candidate Commonplace feature

Define a reusable staged protocol for transforming/evaluative workflows:

1. incident or target inventory;
2. candidate design;
3. independent review of the design;
4. fixture construction;
5. deterministic preflight;
6. non-analysed smoke run;
7. freeze;
8. explicit launch authorization;
9. execution;
10. evidence reconciliation before result claims.

Each phase should retain its artifact and name the actor/dispatch that approved progression. A single session may do mechanical adjacent phases, but it cannot self-certify a judgment-heavy phase and its independent review.

#### Adoption test

A workflow cannot mark the experiment complete or authorized when design review, preflight, or evidence reconciliation is missing, performed by an undeclared role, or merely asserted in free prose.

## Cross-cutting design principle

The incident’s failures share one shape: **local validity did not compose into workflow validity**.

- Individual markdown files were well-formed.
- Hashes correctly described bytes.
- Review jobs produced parseable outcomes.
- Freshness tracking correctly noticed later edits.
- The collection contract was usable as a review dependency.

Yet the assembled workflow remained invalid because the wrong sample was called held out, required evidence was unavailable, copied paths changed meaning, prose isolation did not match filesystem access, evidence surfaces were incomplete, and one context certified its own work across too many roles.

This suggests a Commonplace feature boundary: deterministic validation and pairwise review freshness should remain narrow, while **workflow manifests** should verify how those valid parts compose. The framework need not become a general experiment platform. It can provide a small set of compositional checks—snapshot identity, evidence access, rendered prompt paths, provenance completeness, phase state, and artifact reconciliation—that benefit review batches, revision workflows, and agent evaluations alike.

## Proposed feature priority

### Priority 1 — cheap, deterministic, broadly reusable

1. Rendered-prompt path/scope linting.
2. Fixture link validation under staged repository-relative paths.
3. Review evidence completeness reconciliation.
4. Batch snapshot-status reporting (`current`, `historical`, `partially stale`).
5. Mandatory provenance when independence/replication is claimed.

### Priority 2 — protocol and state vocabulary

6. Material-complete vs preflight-passed vs analysis-reviewed vs launch-authorized states.
7. Candidate/fitted/heldout-evaluated/production criterion lifecycle.
8. Evidence-access declarations on criteria.
9. Candidate criterion overlays that do not mutate live contracts.

### Priority 3 — heavier orchestration support

10. Sealed role-specific fixture construction.
11. Phase-gated workflow manifests with role separation.
12. Evaluation-label bundles and blinded adjudication metadata.

The priority order reflects implementation leverage, not epistemic importance. The Priority 1 checks would have blocked several failures before any paid model call and do not require Commonplace to own statistical analysis or model dispatch.

## Minimum restart protocol derived from the incident

A future attempt should proceed as follows:

1. Retain the failed preparation unchanged as an incident fixture.
2. Write a candidate mechanism-level rubric without editing live collection contracts.
3. Obtain or construct a labelled holdout not used to write the rubric; if none exists, state that sensitivity is unevaluated.
4. Have an independent process review the estimand, experimental unit, sample-size rationale, tie/missingness handling, and interaction interpretation.
5. Stage one minimal writer fixture per condition under identical repository-relative layouts.
6. Remove the target artifact, other outputs, assignment keys, and unrelated project files from worker-visible roots.
7. Render every writer and judge prompt, then run deterministic path, scope, placeholder, link, and hash checks.
8. Ensure judge bundles include all evidence required by the rubric.
9. Run one explicitly non-analysed smoke execution to test tooling and output contracts; do not fold it into the study.
10. Freeze materials only after preflight and review are complete.
11. Require separate operator authorization to launch.
12. Reconcile all database rows, files, provenance, retries, exclusions, and report claims before unblinding or publishing results.

## Claims this incident does and does not support

It supports:

- cited text can still contain unattributed evaluation;
- a criterion can locate a passage and rationalize away the violation;
- fitted-on-test-set success is not validation;
- prompt scope, filesystem scope, and evidence requirements need mechanical alignment;
- review freshness alone does not make a corpus-wide summary current;
- durable experimental evidence needs reconciliation across files and local state; and
- large agent workflows need explicit phase and role boundaries.

It does not support:

- a measured sensitivity or specificity for either criterion version;
- a trustworthy estimate that all live notes were defective;
- a power claim for the unlaunched factorial;
- a conclusion about the causal effect of verdicts or reminders;
- a claim that three same-named output replicates were independently executed; or
- a claim that the proposed Commonplace features are already the cheapest correct implementation.

## Source status

This report is a first-party reconstruction from retained project artifacts: prompts, criteria, review outputs, manifests, database state, commit history, and workshop reports. It contains no external research claims. When ingested into Commonplace, it should be treated as a practitioner incident report and feature-discovery source, not as independent empirical validation of the proposed framework changes.
