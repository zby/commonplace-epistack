# Writing conventions for kb/instructions/

## Register

Prescriptive — imperative procedures and how-to guidance for operators and agents working this repo's casework. Follows the shipped conventions at `kb/commonplace/instructions/COLLECTION.md`; this file records only project-level decisions.

## Quality goal

An instruction is worth keeping when an operator or agent needs step-by-step guidance that can't be reliably reconstructed from theory or reference material alone — typically a procedure that failed the first time it was improvised (the log records the failure; the instruction records the recovery). Case-agnostic procedures only: anything specific to one case's content belongs in that case's `COLLECTION.md` conventions, not here.

## Title and body conventions

Imperative verb-phrase titles. Keep bodies executable on first reading: prerequisites, steps, verification, and known failure modes. Link the `kb/log.md` entry or backlog entry that motivated the instruction where one exists.

## Outbound links

Link to `kb/notes/` for rationale (`rationale` label) and to case `sources/` or `notes/` artifacts only as worked examples (`example` label). Executing readers don't follow links to do the task — the body must suffice.

## Types

- `instruction` (`kb/types/instruction.md`) — default.
