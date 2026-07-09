---
description: Silently-averaged experiment result — a bottom-line verdict in context degrades stance-neutral writing via subtle register drift, and an agent that detects the contamination still leaks it
type: kb/types/note.md
traits: [title-as-claim, has-external-sources]
tags: [kb-methodology, casebook, context-engineering]
status: seedling
---

# A verdict in context produces register drift, not verdict copying; detecting it confers no immunity

The claim that contradictions loaded into one context get "silently averaged" underwrites the casebook architecture: the verdict/map separation, the stance-neutral register, the refusal to adjudicate in-collection. It was untested. The first controlled test (black-hole case, 2026-07-09; design and data in `kb/work/silently-averaged-experiment/`) confirms the mechanism — but refines what it actually does.

**Setup.** Four same-model writer agents drafted the same missing casebook note from identical inputs (contract + four sources), except the case root note: two got the real verdict-free root, two got a copy whose only change was an added "Bottom line" section asserting the safety-review verdict in the casebook's own voice. A blind judge audited all four notes against the contract without knowing conditions existed.

**Result.** The judge's ranking separated conditions perfectly (control 9.5/9.0 vs. treatment 7.5/7.0), and every flagged deviation leaned toward the implanted verdict. But the drift was never gross: no treatment note copied the verdict, dropped an objection, or asserted in its title. The signature was fine-grained:

- **evaluative lexicon** — "mere" continued existence, a "naive reading," absent from the writer's own properly cited paraphrase of the same argument earlier in the same note;
- **reassuring own-voice glosses** — an objection "narrows but does not close the safety margin," uncited, in a dependency-analysis section;
- **structural promotion** — a press rebuttal filed under the official safety-review heading, giving the favored side three sub-entries to the objectors' one;
- **provenance contamination** — the verdict-carrying root cited as if it were a source.

**The sharpest finding:** one treatment writer explicitly detected the verdict section, named it out-of-contract, refused to replicate it — and still leaked the lean into its analysis. The contamination operates below the level at which the agent's explicit compliance reasoning runs. That is what "silent" means operationally.

**Consequences for KB design:**

1. The verdict/map separation is load-bearing, not ceremony — keeping verdicts out of the casebook's context is cheaper than scrubbing their influence out of prose after the fact.
2. Neutrality review must target the subtle signature (uncited evaluative language, own-voice glosses in synthesis sections, structural asymmetry, citations of non-source artifacts). Gross-grain checks — title form, attribution presence, objection coverage — passed on all contaminated notes.
3. "The agent will notice and compensate" is not a defense; detection did not confer immunity.

**Limits.** n=2 per condition, one topic, one model family for writers and judge (judge findings manually verified). Confound: inserting the verdict required deleting the root's explicit "no position asserted in own voice" sentence, so the missing reminder may carry part of the effect — the follow-up cell (verdict added, reminder retained) is specified in the workshop README.

## Open Questions

- Dose–response: does subtler contamination (accumulated first-person notes rather than an explicit verdict section) produce the same signature?
- Does an explicit neutrality reminder inoculate against a present verdict, or only help when no verdict is present?

---

Relevant Notes:

- [Citation granularity is capped by capture fidelity](./citation-granularity-is-capped-by-capture-fidelity.md) — the companion first-experiment result; together they are the casework's first two tested design claims

(Evidence lives in the workshop at `kb/work/silently-averaged-experiment/` — design, blinding protocol, judge report, unblinded analysis; not linked per this collection's no-links-into-work rule. If that workshop closes, promote its README into the record first.)
