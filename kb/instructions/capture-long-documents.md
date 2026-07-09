---
description: Use when capturing a long document (paper PDF, court filing, long article, big HTML page) into any case's sources collection — full-verbatim markdown capture fails; this is the shape that works
type: kb/types/instruction.md
tags: [capture, sources, sub-agents]
---

# Capture long documents as PDF-plus-extraction-layer, and extract mechanically before reading

Two capture failure modes were hit repeatedly on the LHC case's first sourcing pass (2026-07-09, see `kb/log.md`). Both recur for any long document in any case. Follow this procedure instead of improvising.

## Failure modes this avoids

1. **Content-filter kills.** Agents reproducing long verbatim passages of a document into markdown get their output blocked by content filtering; the agent dies mid-capture, sometimes unresumably. Long verbatim reproduction is the trigger — the subject matter is irrelevant (it killed capture of a physics safety review).
2. **Watchdog stalls.** Agents reading large PDFs or raw HTML directly into context stall (600s no-progress watchdog) and die.

## Procedure

1. **Download the original artifact first** (`curl` to the scratchpad), then copy it into the target `sources/` directory with a slug filename (≤70 chars). The PDF (or other original file) is the authoritative verbatim capture — nothing else needs to be verbatim-complete.
2. **Extract mechanically before reading.** For PDFs, read via the Read tool in ≤20-page chunks (or `pdftotext` first for text-heavy documents like court filings). For big HTML, strip tags with a small script (python3 `html.parser` or `re`) to a plain-text file, then Read only the needed portions. Never load a large raw file into context in one pass.
3. **Write the markdown snapshot as an extraction layer, same slug, `.md`:**
   - frontmatter: source URL, capture date, snapshot type; `capture_note` documenting the PDF-vs-markdown division of labor and any pages *not* read;
   - body: bibliographic metadata, the **abstract (or equivalent summary passage) quoted verbatim**, the full section/heading structure, brief own-words per-section summaries, and **at most a few short verbatim quotes** — only passages whose exact wording is load-bearing (headline conclusions, key figures, disputed phrasings).
4. **Promote load-bearing passages to the verbatim layer deliberately.** Citation granularity downstream is capped by what this step preserves (rationale: [citation-granularity-is-capped-by-capture-fidelity](../notes/citation-granularity-is-capped-by-capture-fidelity.md)). If you already know which claims a casebook note will rest on, quote those passages now.
5. **Public-domain exceptions:** court opinions and other public-domain texts may be captured full-verbatim in markdown — but still extract mechanically (step 2) to avoid stalls, and still trim layout artifacts (noting the trim in `capture_note`). Copyrighted press content gets the opposite treatment: headline/byline/date plus only the load-bearing quoted passages, with bracketed `[summary: ...]` condensations for the rest, trim documented in `capture_note`.
6. **Write the `.ingest.md` next to the snapshot** per the target collection's `COLLECTION.md`, then run `commonplace-validate <collection>` and fix frontmatter issues in files you authored (never edit captured content to satisfy validation). Limits that bite in practice: filename slug ≤70 chars, H1 ≤100 chars, frontmatter description ≤200 chars.

## Verification

Done means: original artifact + `.md` snapshot + `.ingest.md` all present; `capture_note` states what is verbatim where and what was left unread; validation passes clean.

Worked examples: the paper captures in `kb/lhc/sources/` (e.g. `lsag-2008-review-safety-lhc-collisions.*`) — example: the PDF-first shape; `sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md` — example: the public-domain full-verbatim exception.
