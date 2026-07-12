# Track B: source metadata and ingest compatibility

Status: **complete** (2026-07-12)

## Results

All seven completion-gate conditions are met. Evidence: `track-b/source-type-inventory.md` (B1 + the B3 verdict), `track-b/ingest-compatibility-report.md` (B4), the `standing` blocks and field spec in `kb/covid/sources/`, four new/updated `backlog-to-commonplace.md` entries (B5), and `kb/notes/standing-is-recorded-by-its-constituents-not-by-a-ranking.md` (the durable note).

**B2 was the easy part, and the track was right that it would be.** Three reclassifications: both *Sancho* documents `conceptual-essay` → `court-opinion`, the Cosmic Log piece `conversation-thread` → `news-article`, with the now-false workaround prose retired in each Classification section. Nothing else in the corpus had a supported target — every other nearest-fit is still nearest-fit.

**B1's finding sharpened the upstream ask beyond a recurrence count.** A closed enum's failure mode is not an absent value; it is a *wrong* value asserted with type-level confidence. `conversation-thread` on a bylined news article and `conceptual-essay` on a federal court order were false statements the type system made about those documents, and they validated clean the whole time. That argues for an open enum *even for genres already met*, which the recurrence argument alone does not. The still-unhoused list is now definitive per case, and includes one gap no ingest had flagged: **lhc needs a commissioned-safety-review genre** — `scientific-paper` is not *wrong* for the LSAG report, merely blind to the commissioning relationship that the Ord-Hillerbrand-Sandberg critique attacks.

**B3 returned yes, with the credit going to an unexpected field.** The `standing` block earned its keep on the COVID cluster, tested against claims live notes make. `independence` was the highest-value field — it converts "three papers agree on zoonotic origin" into "one extended research programme with four shared authors, one of them not even data-independent of the WHO report." `evidentiary_access` + `uncertainty_convention` together make WHO-China's and ODNI's verdicts visibly *incommensurable* rather than rankable. And the block can state a neutrality property of the map about itself: an uncaptured published rebuttal means one side currently holds the last word as an artifact of our capture, not of the literature. Negative results reported rather than buried: `mandate` is vacuous on the five academic papers, `review_process` mostly restates genre + venue, and `disclosed_interests: unknown` conflates "the document discloses nothing" with "our ingest did not record it" — capture debt laundering itself into source description.

**B4 found the corpus disowning its own casebooks.** 26 of 26 `Connections Found` sections opened by declaring their target notes collection empty and their connections "prospective." All 26 sources are cited by live notes. Two sections carried real defects rather than staleness — an asserted citation edge the ingest itself had flagged as unverified (and which does not exist), and a speculative edge conditioned on a fact never checked — both now withdrawn explicitly rather than quietly deleted. The 26 `Recommended Next Action` sections had the identical defect and were rewritten to state live capture debt instead of completed to-dos; that debt list is now the clearest inventory of what the source layer is missing (DEFUSE, the Andersen author-communications record, the Tyshkovskiy & Panchin rebuttal, the APS/IoP/DPG endorsement chain, two unread errata, an abstract-only AHA advisory).

The class of defect is the durable point: **a bootstrapping artifact does not announce that it has expired.** Nothing decayed, nothing broke, nothing failed validation — the prose simply went on describing a repository that had ceased to exist around it. That produced the new **validator-gap** backlog entry, since the condition is trivially checkable and a human reviewer will reliably miss it (each file looks fine in isolation).

**Scope held.** No snapshot, no casebook note body, and no Track A material was touched. The shipped `source_type` enum was not forked; the standing block is additive frontmatter that the shipped schema already permits (`additionalProperties: true`), which is exactly the shape the backlog protocol prescribes.

---

*Original track plan follows, unchanged.*

## Objective

Make the source layer carry the information the casebooks actually lean on: **who is speaking, under what mandate, with what evidentiary access, and what role the document plays in the dispute.** Source genre and `Connections Found` are the two places that information lives, and both drifted out of alignment with the framework upgrade.

This track is not enum hygiene. It touches metadata, but the reason to touch it is epistemic:

- **Genre is part of "on what basis."** A casebook attributes each position to the party that holds it and to the grounds that party offers. A declassified intelligence assessment with element-by-element confidence votes, a multilateral mission report negotiated with a national government, a meta-analysis of cohorts, and a single cohort study are not stylistic variants — they differ in mandate, access, and disclosed uncertainty structure. When all four flatten to one enum value, the map loses at the type level a distinction it is then forced to re-carry in free prose.
- **`Connections Found` is where a source's dialectical role is recorded** — anchor, technical basis, counterpoint, named rebuttal, legal disposition, institutional verdict. That is casebook content, not bookkeeping. Stale prospective prose ("when notes exist, connect this to…") degrades it into a to-do list from a bootstrapping phase that is over.

Track B owns case `.ingest.md` metadata and its compatibility report. It does not touch source snapshots, casebook note bodies, or Track A's writer conditions.

The deterministic verbatim-quote checker is out of scope; it will be implemented directly in Commonplace.

## Standing: the casebook needs it, and must not assert it

A casebook that records only "X says P, Y says not-P" and refuses all notion of weight has not achieved neutrality — it has abdicated. False balance is its own distortion. Readers, and competition reviewers, need purchase on *why* a claim carries the weight it does, and the corpus already leans on this: the Ord/Hillerbrand/Sandberg note maps an attack on the reliability of the safety argument itself rather than on its physics; the LHC root records that CERN's FAQ rests on the LSAG report *as its authority* and flags the independent-endorsement chain as an uncaptured gap; the eggs `COLLECTION.md` anticipates that an `independent-of`/`correlated-with` distinction could matter for how much weight a cluster of studies should carry.

Two facts about authority govern how the KB may represent it.

**Authority is domain-indexed and claim-relative, not a source-level scalar.** ODNI is authoritative about what the intelligence community concluded and at what confidence; it is not authoritative about coronavirus phylogenetics. WHO-China is authoritative about what a mission operating under negotiated access could and could not examine. A single global ranking of sources is not merely risky, it is malformed — it answers a question no reader asks. The useful question is always *for this claim, who has standing, and on what basis*.

**In all three cases, the ranking is itself the contested terrain.** LSAG's authority is exactly what Ord et al. attack. WHO's evidentiary access is exactly what lab-leak proponents attack. Whether observational cohorts can bear weight is exactly the eggs dispute. A KB-voice authority ordering would therefore pre-decide the thing under study — and the silently-averaged result says such a verdict does not stay put: every treatment writer leaked the implanted lean, including the one that consciously detected and refused it. A ranked type system would be a standing verdict in the context of every writer agent this project ever runs.

So the KB makes standing **legible and contested** rather than **asserted**. Four mechanisms, in the KB's voice or the parties':

| Mechanism | KB's own voice? | Why it is safe |
|---|---|---|
| **Capture fidelity** — verbatim / paraphrase / second-hand | Yes (shipped, proven) | Ranks *our* epistemic access, not the source's merit |
| **Distance from evidence** — primary evidence / synthesis / commentary / adjudicative / relay | Yes | Structural and checkable from the document itself |
| **Standing attributes** — mandate, data access, review process, disclosed interests, uncertainty conventions, independence vs. shared cohorts | Yes | Descriptive and sourceable; ranking *material*, not a ranking |
| **Contested standing** — who attacks whose authority, on what grounds | No — attributed to the party who holds it | This is casebook content: an authority dispute is a sub-question like any other |

The single thing that stays out is a KB-voice credibility ordering across parties in a live dispute. Everything a reader needs to form such an ordering goes in; the ordering itself is theirs, and where the parties dispute it, that dispute is mapped.

Genre classification serves the third row. Labelling ODNI an `intelligence-assessment` and WHO-China a `government-report` records *who spoke under what mandate with what access* — never *whose verdict counts for more*. The operative test for any classification decision in this track: it must be defensible from the document itself. If a proposed value can only be justified by an argument about how much the source should be believed, it is the wrong value.

## Known starting state

The upgraded enum adds exactly three values relevant here — `court-opinion`, `news-article`, `official-statement` — so the *supported* reclassification surface is small and already visible:

| Case | File | Current | Available |
|---|---|---|---|
| lhc | `sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order` | `conceptual-essay` | `court-opinion` |
| lhc | `sancho-v-doe-ninth-circuit-2010-memorandum` | `conceptual-essay` | `court-opinion` |
| lhc | `cosmic-log-doomsday-fears-spark-lawsuit-2008` | `conversation-thread` | `news-article` |

The gaps the casework actually cares about remain open upstream: evidence-synthesis (eggs), and the three-way official-statement / government-report / intelligence-assessment split (covid). Track B's job is therefore weighted toward *characterising what is still missing and why it matters to a controversy map*, not toward the three mechanical edits.

## Work sequence

### B1. Inventory genre against casebook need

Build one row per `.ingest.md` across the three cases:

- path and source title;
- current `source_type`;
- best value in the shipped enum;
- whether the Classification prose flags the old value as a nearest-fit workaround;
- **what the genre distinction does for the casebook** — does a live casebook note, or a question a reviewer would plausibly ask, depend on this document's genre being legible? Name the note or the question.
- whether a still-missing genre is load-bearing for the dispute, and how the map currently compensates.

That fifth column is the one that keeps this track honest. Genre precision that no note and no reviewer question uses is precision the project does not need — the same grow-from-need discipline that has kept the link-grammar vocabulary unbuilt across three cases. Precision that a *dispute turns on* — eggs is substantially a fight between evidence syntheses, so "meta-analysis" versus "single cohort" sits on the axis of the controversy — is the opposite, and should be recorded as such.

Use the shipped enum as the only allowed target vocabulary. Do not invent local values to make the table prettier.

**Evidence:** `track-b/source-type-inventory.md`, one row per ingest report, each with an explicit proposed action and a stated casebook consequence.

### B2. Reclassify what is now supported

Apply only supported, semantically clear changes:

- court orders and judicial memoranda → `court-opinion`;
- journalistic coverage → `news-article`;
- agency announcements, guideline statements, and institutional statements → `official-statement` *when that value truly describes the document* — not as a catch-all for anything institutional;
- keep meta-analyses and systematic reviews at `scientific-paper`, and keep formal government and intelligence assessments at the least-wrong supported value, **preserving the unresolved distinction in Classification prose** so the map does not silently lose what the enum cannot hold.

Update Classification prose only where it claims a now-supported value was unavailable. Do not revise substantive source analysis, connections, snapshots, or casebook notes in this pass.

**Evidence:** focused metadata/prose diff plus a before/after classification table.

### B3. Pilot a standing block, local-first, on the COVID case

Genre alone cannot carry standing — `official-statement` will not tell a reader that a mission's access was negotiated with the state under investigation, or that an assessment's confidence levels are element-by-element votes. That material currently sits scattered in Classification and analysis prose, where nothing can find it and nothing checks it.

Following the backlog protocol — build local, prove on a worked case, then log the ask — add a collection-local `standing` block to the ingest reports of **one** case rather than all three. Use COVID: its cluster is the sharpest test, holding a multilateral mission report, a standing advisory body's review, two declassified intelligence products, four papers on both sides, an open letter, and an opinion column, all bearing on the same question.

Fields, each descriptive and defensible from the document:

- `evidential_role` — primary-evidence | synthesis | commentary | adjudicative | relay (distance from the evidence, not quality);
- `review_process` — peer review, editorial, internal, none, as applicable;
- `mandate` — under what authority and remit the document was produced;
- `evidentiary_access` — what data or sites the authors could and could not reach, including access negotiated or denied;
- `disclosed_interests` — funding, affiliation, advocacy commitments, stated conflicts;
- `uncertainty_convention` — how the document expresses confidence (IC confidence levels, statistical CIs, hedged prose, none);
- `independence` — known shared cohorts, shared authorship, or derivation from another captured source.

Every field is either sourced from the document or explicitly `unknown`. `unknown` is a real value and must not be guessed — an unmarked gap is worse than a declared one.

Then check the pilot against its purpose: pick two or three claims a casebook note actually makes, and ask whether the standing block lets a reader see who has standing on *that claim* without the KB telling them who to believe. If it does not, the block is wrong, and saying so is a result.

**Evidence:** `standing` blocks on the ten COVID ingest reports, a collection-local field spec in `kb/covid/sources/COLLECTION.md`, and a short verdict in the inventory on whether the block earned its keep — including any field that proved unusable or unsourceable.

### B4. Audit `Connections Found` for durable source-role judgment

The question is not "does this resemble current skill output." It is: **does this section tell a reader what role the source plays in the dispute, and is that still true?**

Audit each section for:

- prospective language ("when notes exist", "should connect to") left over from bootstrapping, now that the notes exist;
- references to notes that did not exist at ingest time but do now;
- broad lists of other captured sources with no role judgment attached;
- references to generated connect reports (ephemeral discovery surfaces that should not be cited);
- weak, speculative, duplicate, or stale edges;
- role judgments that are *wrong or reversed* relative to how the casebook now maps the source — the only category here that is a live defect for a reviewer rather than untidiness.

Classify each as `compatible`, `minor stale prose`, or `substantive redistillation needed`. Fix only minor, unambiguous stale prose in this track. Route substantive redistillation to explicit follow-up; do not casually rewrite source analysis.

**Evidence:** `track-b/ingest-compatibility-report.md` with counts, cited examples, edits made, and deferred items — each deferred item naming the casebook consequence of leaving it.

### B5. Validate, and turn the gaps into findings

- Validate all three case source collections after metadata edits.
- Annotate the existing source-type backlog entries as **partially adopted**: `court-opinion`, `news-article`, `official-statement` are shipped; evidence-synthesis, government-report, and intelligence-assessment remain open.
- Annotate the ingest/connect entry as **adopted upstream**, keeping any redistillation debt from B4 as *project* work, not an upstream gap.
- Log the standing block as a new entry — **type gap** if it earned its keep, **methodology note** if the pilot showed prose was enough.

Two findings come out of this track, and they are the transferable result rather than a chore.

**The genre gap recurs, differently each time.** Each case broke the enum in a *different* place — court-opinion/news-article (lhc), evidence-synthesis (eggs), the official/government/intelligence split (covid). The genres a controversy needs are not predictable from the framework's vantage before the controversy is worked. That is the argument for an open enum with a guarded default list, now three-for-three rather than anecdotal.

**Standing must be legible without being asserted.** Genre carries only a fragment of it; the rest is mandate, access, review process, disclosed interests, uncertainty conventions, and independence. A casebook needs all of it, because a map that refuses all weight is false balance, not neutrality — and it must record all of it descriptively, because in a live controversy the authority ranking is part of what is contested, and an asserted ranking would pre-decide the case (with the silently-averaged drift result as evidence that such a verdict does not stay confined to the field it is written in). The upstream ask and the constraint travel together: an open genre vocabulary and a standing block are safe only while both stay descriptive of who spoke under what warrant, never of whose verdict counts for more.

**Evidence:** clean validation across all source collections; backlog annotations linked to the inventory and report; both findings stated with their case evidence.

## Durable outputs

Beyond corrected metadata, this track should leave behind:

- a **candidate `kb/notes/` note** on standing: authority in a contested case is domain-indexed and claim-relative, so a KB maps it by recording its constituents (fidelity, distance from evidence, mandate, access, interests, independence) and by treating authority disputes as first-class sub-questions — not by ordering sources in its own voice;
- a **sharpened backlog entry** carrying the genre-recurrence argument and the standing block upstream;
- a corpus in which a reviewer can see, from the source layer alone, who spoke under what warrant — and can form their own weighting, including on the axes the parties themselves are fighting over.

If B1 or B3 shows that a distinction no live note and no plausible reviewer question depends on, say so plainly and drop it. Negative results are results here.

## Non-goals

- Do not implement or prototype quote checking.
- Do not fork the shipped `source_type` enum locally — that ask goes upstream, and the workaround stays visible in prose. (The `standing` block in B3 is a separate, additive local artifact, which is exactly what the backlog protocol prescribes.)
- Do not re-ingest, rewrite, or replace source snapshots.
- Do not assert a KB-voice credibility ordering across parties to a live dispute — record what an ordering would be built from, and attribute the orderings the parties themselves assert.
- Do not add genre or standing precision no note and no reviewer question uses.
- Do not guess a standing field to avoid writing `unknown`.
- Do not rewrite substantive source analysis merely to make old files resemble the latest skill output.
- Do not block Track A; ingest reports are not writer inputs in that experiment.

## Completion gate

Track B completes when:

1. every ingest report has an inventoried classification decision **with its casebook consequence stated**;
2. all clearly supported reclassifications and the corresponding stale workaround prose are corrected;
3. the COVID case carries a standing block with a verdict on whether it earned its keep, tested against claims live casebook notes actually make;
4. every `Connections Found` section has a compatibility disposition, and any wrong-or-reversed role judgment is either fixed or explicitly routed;
5. all three source collections validate cleanly;
6. the backlog distinguishes adopted improvements from still-open genre gaps and local redistillation debt, and states both findings — genre recurrence and legible-but-unasserted standing — with their case evidence; and
7. the durable standing note is either drafted or explicitly declined with a reason.
