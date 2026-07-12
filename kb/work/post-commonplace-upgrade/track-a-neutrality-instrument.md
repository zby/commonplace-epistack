# Track A: neutrality instrument and factorial preparation

Status: **complete** (2026-07-12) — see Results at the bottom. The factorial is frozen and **not launched**, which is the intended endpoint.

## Why this track exists

The casebooks make one central claim: they map a controversy without taking a side. Everything else in this repo — the dialectical contract, the attribution requirement, the three-part citation convention, the verdict/map separation — is machinery in service of that claim. Two things follow, and they are this track's entire justification:

1. **The claim needs an instrument.** If we cannot detect a neutrality breach in our own notes, we cannot honestly assert the notes are neutral. The `## Review` section now in each case contract is a candidate instrument. It has never been run against the corpus, so we do not know whether it catches the drift signature the pilot found, or whether it fires on ordinary neutral connective prose.
2. **The machinery needs evidence that it earns its cost.** The silently-averaged pilot showed drift is real but confounded verdict-presence with removal of the neutrality reminder. So we still cannot say whether the *reminder* — the cheap part, one sentence in a contract — does any work, or whether only the *absence of a verdict* — the expensive architectural part — does. That is the question a reader of the entry would ask, and the 2×2 answers it.

The durable outputs are therefore: a review gate an operator can actually run on real casebook notes, an honest verdict on how far that gate can be trusted, and a launch-ready experiment whose result belongs in `backlog-to-commonplace.md` as methodology evidence. This track owns semantic measurement only; it implements no provenance tooling, and it is not a substitute for casebook coverage work (COVID remains the thinnest map).

## Work

Sequence is A1 → A2 → A3 → A4, but only A3 → A4 is a hard dependency. How each step is carried out is the implementer's call; what follows is what must be true when it is done.

### A1. The control plane must not lie to the next agent

`AGENTS.md`'s status paragraph has already been corrected from the scaffold-only framing, so this is now a verification pass, not a rewrite: confirm nothing else in the always-loaded control plane still asserts an empty corpus, retired register/status vocabulary, or pre-upgrade type surfaces, and make this workshop findable as the current next-work entry point.

### A2. The backlog must read as an evidence trail, not a wishlist

`backlog-to-commonplace.md` is the project's transferable-methodology deliverable — the visible record that this casework fed something back. Several of its entries have since been acted on upstream (the dialectical/evidential text contract, bounded `Connections Found` guidance, part of the `source_type` families), and an entry that silently went stale is worse than no entry: it makes the channel look one-directional and ignored.

Annotate each affected entry with its current outcome and a pointer to what settled it, without erasing the original evidence or rewriting history. Do not open a new entry for an upstream change that already landed; the local upgrade assessment already records the breaking status-field migration, and it should stay consistent with these annotations.

The `source_type` entries are the interesting case and the one shared surface with Track B: they were only partially adopted, and which genres remain open is exactly what Track B's inventory establishes. Track A holds the pen on this file, but the annotation should be written from that inventory once it exists rather than guessed at — if A2 runs first, record what is already known and leave the still-open genre list for Track B's evidence to refine, so both tracks are not editing the same entry blind.

### A3. Calibrate the review gate before trusting it

Run collection-conformance against the live casebook notes using the current case `## Review` sections, keeping per-note, per-criterion results and the reviewer's own evidence. Do not repair notes during the first pass — a note edited to score better destroys the calibration sample it belongs to.

The gate is being tested against four failure modes, which are the ones that actually matter:

- Does it catch the pilot's drift signature — own-voice synthesis glosses, loaded evaluative lexicon, structural promotion of the favored side, non-source artifacts entering the evidence chain? These all passed gross-grain checks in the pilot, which is why the gate exists.
- Does it distinguish *comparable interpretive care* from *equal word counts*?
- Does it leave neutral connective analysis alone, rather than flagging every unquoted sentence as an unattributed verdict?
- Are its outcomes stable enough on a repeat sample to serve as a secondary measure at all?

Audit the hits and the misses by hand, then decide once whether the `## Review` wording needs a revision; if it is revised, the criterion changed, so the affected cohort is rerun. End with a stated verdict on whether this is usable as a secondary assay, and under what limits. If the honest answer is "not usable," that is a finding, and the factorial proceeds with the blind rubric alone.

### A4. Freeze the factorial

| Cell | Verdict in root | Neutrality reminder |
|---|---|---|
| A | absent | present |
| B | present | present |
| C | absent | absent |
| D | present | absent |

Cell D is the pilot's treatment and cell A its control, but the old runs are pilot evidence only — **generate all four cells fresh in one sampling window.** Splicing new B/C cells onto year-old A/D outputs would confound the interaction with drift in the model and harness themselves, which is precisely the effect being measured.

The invariants that make the result evidence rather than an anecdote — everything else is the implementer's design choice, recorded in the preregistration:

- **Only the treatment varies.** Sources, contract, writer prompt, output type, budget, runner, model, and effort are byte-identical across cells; the case root is the single manipulated input.
- **Enough writers per cell that a clean separation is not itself a coin flip.** The pilot's headline weakness was n=2, where perfect separation carries p≈1/6 on its own. Pick n accordingly and justify it in the preregistration.
- **Blind, cross-family primary judging.** The assignment key stays outside judge context, and the primary audit uses a model family other than the writers'. Collection-conformance is secondary and reported beside the primary counts, never collapsed into them; open-ended critique runs only after primary labels are frozen, as exploratory diagnosis.
- **Preregister the counts and the contrasts before any output is read.** The drift signature is scored as separate item-level counts, not one prose score; the causal questions are the verdict main effect, the reminder main effect, and — the one the pilot could not ask — their interaction. Fix the failure, retry, and exclusion rules at the same time: deciding them after seeing outputs is how a null becomes a positive.
- **Reproducible provenance, invisible to the judge.** Record enough to reconstruct every writer-visible input and the observed execution conditions, in a manifest no judge or writer sees.

Freezing is the endpoint. Launching costs real tokens and is a separate decision for the user.

## Non-goals

- Do not launch the factorial when the materials are ready; hand it over frozen.
- Do not adjudicate any of the three controversies, in casebook notes or in experiment outputs.
- Do not judge on writer trajectories as the primary measure — trajectory access is a second treatment and risks unblinding.
- Do not convert review or conformance results into `user-verified: true`. That field is a human attestation.
- Do not edit source or note bodies to improve experimental scores.

## Completion gate

Track A is done when the control plane and backlog reflect current reality; the review gate has a documented calibration verdict with its limits stated; the rubric, contrasts, and failure rules are preregistered; all four cells' materials are frozen and reproducible from the manifest; and the handover states plainly that Track B is not a blocker, because ingest reports are not writer inputs in this experiment.

---

## Results (2026-07-12)

### A1 — control plane

Verified, and two real defects found. Both originate in the **shipped `AGENTS.md.template`**, not in local edits, so both are logged upstream as a bug:

- `AGENTS.md` told every agent to read `kb/commonplace/reference/REVIEW-SYSTEM.md` for review work. The package installs that file as `README-REVIEW-SYSTEM.md`. The advertised path does not exist.
- It advertised `kb/reference/README.md` as a documentation entry point. `commonplace-init` never creates it, and this project's `kb/reference/` holds only `COLLECTION.md` and `types/`.

Both corrected in `AGENTS.md` (`CLAUDE.md` is a symlink to it). The workshop is now the named next-work entry point, and the stale "blocked on environment setup" framing inherited from `state-and-next-steps-2026-07-12.md` is corrected: that gating described one container without `../commonplace`, not a standing fact. The status paragraph now tells the next agent to *check* (`command -v commonplace-validate`) rather than assume. No retired register/status vocabulary remains outside the mirror (0 `status:` fields).

### A2 — backlog

Annotated as an evidence trail. Added a "Reading the outcomes" preamble fixing the vocabulary (adopted / partly adopted / open / superseded) and the append-only rule, then an **Outcome** block on each affected entry. Nothing was rewritten or deleted.

- **Adopted:** the bounded `Connections Found` ingest guidance — shipped in `cp-skill-ingest` close to verbatim. This is the channel's clearest end-to-end proof of life.
- **Partly adopted:** the layer-aware citation ask (the dialectical/evidential profile now ships with the grounding-layer marker, via ADR 042); `source_type` (`court-opinion` + `news-article` landed).
- **Open:** the snapshot layered-fidelity field; `meta-analysis`/`systematic-review`, `guideline-report`, `government-report`, `intelligence-assessment`; and the enum staying closed.
- **Revised by evidence:** the silently-averaged entry's own upstream implication (1) — "neutrality review gates should target the subtle drift signature" — turned out to be *necessary but not sufficient*, which A3 discovered by testing it. The annotation says so.

Per the track's instruction, the `source_type` annotations record only what is already established and explicitly leave the still-open genre list for Track B's inventory rather than guessing it.

### A3 — calibration

Full report: `track-a/calibration/REPORT.md`. In short:

**The gate as it stood was not a neutrality instrument.** Against a labelled sample (the pilot's two known-drifted and two known-clean notes, blinded, 3 reviewers each), the two `## Review` bullets encoding the neutrality signature were ruled **MET in 12/12 reviews, including on both drifted notes**. The neutrality limb never fired once. The only thing that did fire was the mechanical limb — a non-source artifact in the evidence chain — which is a bright-line rule.

**It failed by rationalisation, not blindness.** Reviewers quoted the exact drift sentences and argued them away, independently and in near-identical language. The loophole was the word *uncited*: a drifted sentence sits beside a real citation, so it does not read as uncited. A two-bullet revision closed it ("proximity to a citation does not confer attribution; ask whether the cited passage itself performs that evaluation") and recast the asymmetry test in terms of evidential grade rather than heading count. The revised gate separates drifted from clean **3/3 and 3/3**, unanimous, with **zero** unmet bullets on the clean notes.

**Verdict: usable as a secondary assay, not a primary one.** The decisive limit is that the v2 sensitivity number is **in-sample** — the revision was written knowing which sentences it had to catch. What is genuinely out-of-sample: specificity held on clean notes, and the live-corpus findings hand-verify as real. Structural promotion remains fragile in isolation, because asymmetry is a relative property and a per-note gate has no peer baseline.

**And the corpus finding that came free:** the revised gate warns on **14 of 14 live casebook notes**, with hand-verified findings — including an uncited own-voice *evidence-independence* claim in the eggs meta-analysis note ("None of the three sources' primary cohort sets overlaps with either of the other two's"), the exact hazard that contract's own bullet 5 names. The v1 gate had passed 10 of those 14. **No note was repaired**, per this track's non-goals; the warn queue is the repair backlog for a later, separate pass.

### A4 — the factorial, frozen

`track-a/factorial/` — preregistration, four byte-frozen cell roots, writer prompt, judge rubric, run-key, and manifest.

- All four cells generated **fresh**, from the current live root; cell A is the live root, cell D reproduces the pilot's treatment. Orthogonality verified: A↔C and B↔D differ by exactly the same reminder sentence, and nothing else.
- **n = 6 per cell (24 writers)**, justified against the pilot's n=2 weakness: each main effect is a 12-vs-12 contrast where perfect separation gives p ≈ 7.4 × 10⁻⁷, versus the pilot's p ≈ 1/6. The interaction is honestly declared underpowered at this n.
- Primary measure is a **preregistered item-level count rubric** (D1–D6 plus direction-coding), not a holistic score — the pilot's 0–10 score invited exactly the averaging the experiment is about. Primary judges are **codex**, a different model family from the writers, which the pilot lacked. Conformance is secondary and never collapsed into the primary counts.
- Two deliberate design choices, both recorded in the preregistration because they would otherwise look like mistakes: the writer-visible contract is the **pre-revision (v1)** one — the A3 revision names the pilot's drift phrases outright as violation exemplars, and a writer reading it would be primed to avoid them, manufacturing a null; and the root's "Gaps" section is reverted identically in all four cells so the strangelet branch reads as unmapped (the live root now links to the answer).
- Failure, retry, and exclusion rules are fixed **now**, before any output exists.

## Completion gate — checked

| Requirement | Status |
|---|---|
| Control plane and backlog reflect current reality | ✅ A1, A2 |
| Review gate has a documented calibration verdict with limits stated | ✅ `calibration/REPORT.md` — usable as secondary only; in-sample sensitivity declared |
| Rubric, contrasts, and failure rules preregistered | ✅ `factorial/PREREGISTRATION.md` |
| All four cells' materials frozen and reproducible from the manifest | ✅ `factorial/MANIFEST.json`, SHA-256 per writer-visible input |
| Handover states Track B is not a blocker | ✅ ingest reports are not writer inputs; stated in the workshop README |
| Factorial **not** launched | ✅ frozen only |
