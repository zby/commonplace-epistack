---
description: Provenance experiment result — passage-level citation needs no locator type, but what a claim can cite is bounded by which capture layer (verbatim, paraphrase, second-hand) holds the passage
type: kb/types/note.md
traits: [title-as-claim]
tags: [kb-methodology, provenance, casebook]
status: seedling
---

# Citation granularity is capped by capture fidelity, not by link syntax

The open design question for source-grounded casebooks was whether claims need a structured source-span locator type, or whether file-level links to source snapshots suffice. The first worked case (five casebook notes over eight captured sources in the black-hole case) answered: neither framing names the real constraint.

**File-level links alone never survived contact with real writing.** Every attributed proposition in every note ended up carrying passage-level pointing — a quote, a section number, a heading — because the casebook contract's verification affordance ("can a reader check the cited passage still says this?") demands it. Zero of the ~40 citations written were bare file links. The pressure toward span-level citation is real and universal.

**But no structured locator type was needed.** A three-part prose convention did all the work: file link + prose locator (section/heading) + grounding-layer marker. Note authors converged on it independently without coordination, which is evidence the convention sits at a natural grain.

**The binding constraint turned out to be the capture layer, not the link mechanism.** Long sources cannot be captured verbatim into markdown at full fidelity (context limits, copyright trims, and output-filter blocks on mass verbatim reproduction all force extraction-layer snapshots — thin verbatim layer, own-words paraphrase for the rest, sibling PDF as the authoritative artifact). So a citation's real granularity is set by which layer holds the passage:

- *verbatim layer* — the claim can quote, and a reviewer can string-match the quote against the snapshot;
- *paraphrase layer* — the claim cites the snapshot's own-words summary; verification requires the sibling PDF, so the citation must say so ("snapshot §4 summary, paraphrase layer") and must not use quotation marks;
- *second-hand* — the captured text is itself another party's restatement (a court restating a complaint; a news article quoting a court order whose original is no longer served); the citation must name the intermediary, because the provenance chain has a party in the middle whose fidelity is an assumption.

A span-locator design that only encodes *where* in a file a passage sits misses this: two spans at the same file offset can differ in provenance quality by a full layer. Any future locator type should encode the layer, not just the span.

**Consequence for capture policy:** provenance quality is decided at ingest time, before any note is written. If a passage will be load-bearing for a claim, it must be promoted into the snapshot's verbatim layer during capture (or the note author must go back to the PDF and quote-mine it) — no citation convention downstream can recover fidelity the capture step didn't preserve. The worked notes' "Gaps in this map" sections list exactly which propositions are stuck at paraphrase grade, which makes the debt visible and repayable.

## Open Questions

- Does a review gate that re-verifies verbatim quotes against snapshots (string-match) pay for itself? It would give the verbatim layer a machine-checkable staleness property the paraphrase layer can't have.
- Does the second worked case (covid or eggs) reproduce the same convention, or does e.g. forum-thread sourcing (many small utterances rather than long papers) change the natural grain?

---

Relevant Notes:

- [kb/lhc/notes/COLLECTION.md citation-granularity section](../lhc/notes/COLLECTION.md) — proven-on: the black-hole case contract now mandates the three-part convention
- [The Plaga/Giddings–Mangano dispute note](../lhc/notes/plaga-giddings-mangano-metastable-black-hole-dispute.md) — evidence: the note whose "Gaps in this map" section most sharply shows paraphrase-grade citations marked as debt
