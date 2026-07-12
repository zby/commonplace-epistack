# Track B / B4: `Connections Found` compatibility report

Status: **complete** (2026-07-12)

The audit question was not "does this resemble current skill output." It was: **does this section tell a reader what role the source plays in the dispute, and is that still true?**

## Headline

**26 of 26 `Connections Found` sections opened with a statement that was false.** Every ingest in all three cases began with some form of:

> "kb/covid/notes/ is empty (no casebook notes exist yet in this case namespace). No connect discovery was run against casebook notes since there is nothing yet to connect to; this ingest instead records prospective connections for when casebook notes are written."

The notes exist. All 26 sources are cited by at least one live casebook note — verified by grep, not assumed. Every ingest report in this repository was telling a reader that the casebook it belongs to had not been started.

This is not untidiness. The `Connections Found` section is where a source's **dialectical role** is recorded — anchor, technical basis, counterpoint, named rebuttal, legal disposition, institutional verdict. Leaving it as a bootstrapping to-do list means the source layer does not say what any source is *for*. A reviewer opening any ingest report would have concluded the project was at day one.

## Dispositions

| disposition | count | handling |
|---|---|---|
| `minor stale prose` | 24 | Fixed in this pass |
| `substantive redistillation needed` | 2 | Fixed in this pass — see below; both were wrong-or-reversed role judgments, the one category the track calls a live defect rather than untidiness |
| `compatible` | 0 | — |

Not one section was compatible as written.

### The two substantive defects

**1. `plaga-2008-...ingest.md` asserted a citation relationship that does not exist.** The section claimed Plaga "is cited approvingly-but-critically by Ord, Hillerbrand & Sandberg" — and then, in the same sentence, conceded the connection was "inferential, based on shared subject matter and timing, not a direct citation, and should be verified against the ohs bibliography before being asserted." It was never verified, and it sat in the corpus as an assertion anyway. The OHS capture contains no citation of Plaga, and the casebook's OHS note relates the two only as adjacent branches of the map. **Fixed:** the edge is withdrawn explicitly, with a sentence saying it was withdrawn and why. The accurate relationship (both dispute the safety case without disputing its physics) is stated in its place.

**2. `pekar-2022-...ingest.md` carried a speculative edge hedged on a fact it never checked.** It claimed the paper "bears on the lab-leak-side dating arguments already captured in this collection (e.g., `bloom-et-al-2021-...`, **if that source discusses timing/molecular-clock questions**)." It does not — the Bloom letter is a process appeal that takes no position on molecular-clock dating. **Fixed:** edge withdrawn as speculative, with the withdrawal stated.

Both defects share a signature worth naming: **an ingest hedging a claim it could have checked, and the hedge decaying into an assertion.** A reader skimming for the source's role sees the claim, not the caveat trailing it.

### The stale-prose class (24)

Beyond the universal false preamble, the recurring items:

- **Sources described as uncaptured that are captured.** `segreto-deigin` and `wade` both said Andersen et al. "Proximal Origin" was "not separately captured in this collection as of this ingest." It is — and the furin note is built on the confrontation between them. `giddings-mangano-2008-comments` asked whether "the concurrently-writing agent's LSAG capture" existed. It does.
- **References to concurrent capture runs** that finished nine days ago — "once that capture lands," "being captured concurrently in this same run," "a concurrent capture effort is separately bringing in…" (rong, drouin-chartier, carson, dietary-guidelines, zhong).
- **A wrong filename.** `zhong-2019` referred to `rong-2013-egg-consumption-chd-stroke-dose-response-meta-analysis.md`; the actual file is `rong-2013-egg-chd-stroke-dose-response-meta-analysis.md`. It was in backticks, not a link, so no validator would ever have caught it.

## What replaced them

Each section now states the source's durable role in the dispute and links the casebook notes that rest on it, with the collection's footer-label grammar (`evidence`, `derived-from`, `compares-with`). The role judgments are the ones the casebook actually makes — for example:

- `who-2021` — the anchor institutional verdict, and the only investigation with in-country access, negotiated with the state under investigation
- `odni-2021` — **not an independent assessment**: the same product as the 2023 release at a shallower declassification depth, so counting them as two converging verdicts inflates the evidence base by one
- `bloom-et-al-2021` — argues the question is *open*, never that lab origin is right; a note citing it as evidence *for* the lab hypothesis would misread it
- `barnard-2019` — meta-level evidence about the *literature*, not about eggs; does not name Zhong, Rong or Drouin-Chartier and must not be read as impeaching them by proximity
- `sancho-*` — the litigation ended with no court ruling on the physics; the map uses both documents to say so

The good judgments already in these sections were kept, not rewritten. Several were sharp and load-bearing — Barnard's don't-impeach-by-proximity caveat, the ODNI textual-identity finding, the Bloom letter's boundary — and all survive.

## Also fixed: `Recommended Next Action` (26 of 26)

Out of the audit's literal scope, but the same defect and the same class of harm: every one of these sections was a bootstrapping to-do list for casebook notes that now exist ("When kb/covid/notes/ casebook work begins, write a stance-neutral note establishing…"). Left alone, the corpus would say in one section that the casebook exists and in the next that it has not been started.

Rewritten to state what is *actually* outstanding. **The live capture debt each one carried was preserved, and it is worth reading as a list** — this is now the clearest inventory of what the source layer is missing:

| case | outstanding |
|---|---|
| covid | The **DEFUSE grant proposal** is uncaptured — the strongest documentary source the lab-hypothesis side rests on, and the largest single gap in the covid source layer |
| covid | The **Andersen author-communications controversy** has no captured source, so the casebook cannot represent it *at all* — a real hole, since that controversy is part of how the paper's standing is disputed |
| covid | **Tyshkovskiy & Panchin's published rebuttal** of Segreto & Deigin is uncaptured; the captured exchange therefore leaves the lab-side paper with the last word, as an artifact of capture rather than of the literature |
| covid | Errata for Pekar (2023-10-13) and Worobey (2024-03-14) are unread |
| covid | No SAGO output after June 2022 is captured, so the WHO side of the institutional layer is deliberately, not accidentally, out of date |
| lhc | The **independent-endorsement chain** (APS, IoP, DPG) is asserted in CERN's FAQ but not captured from the endorsing bodies — and it is exactly what the argument-reliability critique presses on |
| lhc | The Ninth Circuit memorandum is **second-hand**: it survives only inside a news article, never diffed against a primary copy |
| lhc | Tegmark & Bostrom (2005) on anthropic corrections to the cosmic-ray argument is uncaptured |
| lhc | Giddings & Mangano §§3–8 (the quantitative derivations) are unread |
| eggs | The AHA advisory is **abstract-only** (paywalled); its egg-count guidance is grounded second-hand |
| eggs | The Tufts/Egg-Nutrition-Center-funded meta-analysis Barnard names is uncaptured |

Nothing was deferred to follow-up: both substantive defects were unambiguous once checked, and checking them cost one grep each.

## The finding

The upstream instruction gap that produced this — *ingest should distill connect reports into durable source-role prose, not preserve prospective inventories* — was logged on 2026-07-09 and **has shipped** (`cp-skill-ingest` now says exactly that, and handles the no-notes-yet case by stopping rather than writing a prospective inventory). The framework is fixed. This repo's *existing* ingests were written before the fix and were never re-derived.

That is the durable lesson, and it is not about connect reports: **a bootstrapping artifact does not announce that it has expired.** These sections were correct when written — the casebooks really were empty. Nothing in the KB decayed, no validator could fire, and no link broke; the prose simply went on describing a world that had moved. The condition that made 26 sections false is not detectable by any check the framework has, because it is not a property of the file. It is a property of the file's relationship to a collection that filled up around it.

The cheap mechanism that would have caught it: an ingest report claiming its target collection is empty is checkable against whether that collection is, in fact, empty. That is a validator-shaped observation, and it is the one this track sends upstream.
