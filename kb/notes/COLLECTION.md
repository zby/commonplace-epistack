# Writing conventions for kb/notes/

## Register

Theoretical — transferable claims about what is true (mechanisms, arguments, definitions). This collection follows the same conventions as the shipped Commonplace library's notes collection (`kb/commonplace/notes/COLLECTION.md`); this file records only where this project departs from that model.

## Quality goal

A note is worth keeping when it changes how a reader would build or operate a KB. In this project that means: transferable KB-methodology insights surfaced by the three cases' casework (register/type/link design, provenance patterns, capture patterns). Pattern-recording without explanation belongs in `kb/log.md`; case-specific content belongs in the case namespace.

## Title and body conventions

Claim-as-title, as upstream: the title is a proposition the note defends. Put the main claim or mechanism near the top; keep notes short enough to read in one sitting. When a note's claim was proven on a worked case, name the case and link the artifacts that constitute the evidence.

## Outbound links

Link into case namespaces (`kb/lhc/`, `kb/covid/`, `kb/eggs/`) when a worked case is the evidence for a claim — label `evidence` or `proven-on`. Link into `kb/commonplace/notes/` and `kb/commonplace/reference/` for shipped theory a claim extends or contradicts — plain connective labels (`extends`, `contradicts`, `see-also`). Do not link into `kb/work/` from durable notes.

## Types

- `note` (`kb/types/note.md`) — default; use upstream traits (`title-as-claim`, etc.) as they apply.

Collection-local types under `./types/` as needed (none yet).
