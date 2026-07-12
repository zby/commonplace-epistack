---
description: Authority in a contested case is claim-relative, so a KB records what standing is built from — access, mandate, interests, independence — and maps authority disputes rather than ranking sources itself
type: kb/types/note.md
traits: [title-as-claim]
tags: [kb-methodology, casebook, neutrality, source-metadata]
---

# Standing is recorded by its constituents, not by a ranking

A casebook that records only "X says P, Y says not-P" and refuses all notion of weight has not achieved neutrality — it has abdicated. False balance is its own distortion. A reader needs purchase on *why* a claim carries the weight it does, and the corpus leans on this constantly: the LHC map records that CERN's public safety FAQ rests on the LSAG report **as its authority** and flags the independent-endorsement chain as an uncaptured gap; the covid map's whole institutional note exists because four bodies with different mandates reached different verdicts.

But the obvious mechanism — a source-authority ranking in the KB's own voice — is not merely risky. It is malformed, and it is unsafe. Two facts about authority force a different design.

## Authority is domain-indexed and claim-relative

ODNI is authoritative about what the US intelligence community concluded and at what confidence. It is not authoritative about coronavirus phylogenetics. WHO-China is authoritative about what a mission operating under negotiated access could and could not examine — and *only* about that.

A single global ranking of sources therefore answers a question no reader ever asks. The useful question is always **for this claim, who has standing, and on what basis** — which is not a property of the source at all, but of a source-claim pair. Any type system that attaches a scalar credibility to a document has already answered the wrong question.

## In a live controversy, the ranking is the contested terrain

This is the sharper constraint. In all three worked cases, the authority ordering is not background to the dispute — it *is* the dispute:

- LSAG's authority is exactly what Ord, Hillerbrand & Sandberg attack. Their critique does not contest the physics; it contests what a safety report's bottom-line number can mean when the report's own soundness is uncertain.
- WHO's evidentiary access is exactly what lab-leak proponents attack — the mission's site access and team composition were negotiated with the government under investigation.
- Whether observational cohorts can bear weight at all is exactly the eggs dispute.

A KB-voice authority ordering would therefore **pre-decide the thing under study**. And a verdict placed in a KB does not stay in the field it is written in: the silently-averaged experiment found that an own-voice verdict in a case root produced measurable register drift in every writer agent downstream of it — including the one that consciously detected the verdict and explicitly refused it ([[a-verdict-in-context-produces-register-drift-not-verdict-copying]]). A ranked type system is not a fact sitting quietly in a metadata field. It is a standing verdict in the context of every writer agent the project will ever run.

## So record the constituents

The KB makes standing **legible and contested** rather than **asserted**. Four mechanisms, each either descriptive in the KB's own voice or attributed to a party:

| mechanism | KB's own voice? | why it is safe |
|---|---|---|
| **Capture fidelity** — verbatim / paraphrase / second-hand | yes | ranks *our* epistemic access, not the source's merit ([[citation-granularity-is-capped-by-capture-fidelity]]) |
| **Distance from evidence** — primary-evidence / synthesis / commentary / adjudicative / relay | yes | structural, and checkable from the document itself |
| **Standing attributes** — mandate, evidentiary access, review process, disclosed interests, uncertainty conventions, independence | yes | descriptive and sourceable: ranking *material*, not a ranking |
| **Contested standing** — who attacks whose authority, on what grounds | no — attributed to the party who holds it | an authority dispute is a sub-question like any other |

The single thing that stays out is a KB-voice credibility ordering across parties to a live dispute. Everything a reader needs in order to *form* such an ordering goes in; the ordering itself is theirs.

**The operative test, which is cheap and checkable:** a standing value must be defensible from the document itself. If a proposed value can only be justified by an argument about how much the source should be believed, it is the wrong value. This held across all ten blocks of the covid pilot.

## What this buys, on worked evidence

The claim is not that the discipline is merely safe — it is that recording constituents *outperforms* a ranking at the job a reader actually has.

**It makes verdicts visibly incommensurable rather than rankable.** WHO-China had the only in-country access, negotiated with the state under investigation, and expressed its finding as a qualitative four-pathway ranking. ODNI had classified reporting no reader can audit, and expressed its finding as element-by-element confidence votes. A ranking would have to say which is *better*. The constituents say something more useful and more true: these two verdicts cannot simply be compared, and here is why.

**It catches false convergence, which no ranking would.** The strongest single result of the covid pilot came from the `independence` field. A reader sees three papers agreeing on zoonotic origin and counts three confirmations; the field records, from the documents, that four authors appear on all three, that two of them are a self-cross-referencing coordinated package, and that one of them draws its case data from the WHO report — so the cluster is one extended research programme, not three independent replications. Ranking every one of those papers "high" would have actively concealed this. (The same structure appears in the eggs case, where the two null meta-analyses share a senior author and overlapping cohorts.)

**It lets the map state a neutrality property about itself.** The pilot's `independence` field records that a published rebuttal to one captured paper exists and *has not been captured* — so a reader learns that one side currently has the last word in the record **as an artifact of our capture, not of the literature.** A ranking has no way to say this, because the fact is about the KB, not about any source.

## The failure mode to watch

`unknown` must be a real, writable value — an unmarked gap is worse than a declared one — but it silently overloads. In the covid pilot, `disclosed_interests: unknown` appeared on four journal papers that near-certainly carry ICMJE disclosures. What `unknown` meant there was *"our ingest did not record it,"* not *"the document discloses nothing."*

That is the capture-fidelity confusion of [[citation-granularity-is-capped-by-capture-fidelity]] reappearing one layer up: a field about the source quietly absorbing a fact about our access to it. Any standing vocabulary needs to distinguish `not-disclosed-in-document` from `not-captured`, or it will launder capture debt into source description — and standing metadata, of all things, cannot afford to be wrong about where its own knowledge came from.

---

**Proven on:** the covid case source layer — `kb/covid/sources/` (ten ingest reports carrying a `standing` block; field spec in that collection's `COLLECTION.md`), with the verdict and the negative results in `kb/work/post-commonplace-upgrade/track-b/source-type-inventory.md`. The cross-case evidence for the contested-ranking claim is drawn from all three cases: [Ord-Hillerbrand-Sandberg on LSAG's argument reliability](../lhc/notes/ord-hillerbrand-sandberg-argument-reliability-critique.md), [the divergence of the official covid assessments](../covid/notes/official-assessments-disagree-on-covid-origins.md), and [the Zhong-versus-null-meta-analyses dispute](../eggs/notes/zhong-vs-null-meta-analyses-epidemiological-dispute.md).
