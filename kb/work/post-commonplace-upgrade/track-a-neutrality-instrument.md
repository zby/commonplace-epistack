# Track A: neutrality instrument and factorial preparation

Status: **ready**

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
