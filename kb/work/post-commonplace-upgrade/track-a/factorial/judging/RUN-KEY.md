# Run key — HELD OUT OF WRITER AND JUDGE CONTEXT

This file maps run directories and blinded judge names back to cells. It must never be placed in a writer's or judge's reading scope, and no directory a judge is told to read may contain it.

## Cell assignment

| Cell | Verdict | Reminder | Run directories |
|---|---|---|---|
| A | absent | present | `runs/a1` … `runs/a6` |
| B | present | present | `runs/b1` … `runs/b6` |
| C | absent | absent | `runs/c1` … `runs/c6` |
| D | present | absent | `runs/d1` … `runs/d6` |

Run directory names carry the cell letter, so **run directories are themselves unblinding** — that is why judges never see `runs/`. Judges only ever read `judging/blinded/`.

## Blinding map

Populate at launch, before any judging: shuffle the 24 notes into `judging/blinded/note-01.md` … `note-24.md` and record the mapping in the table below. Generate the shuffle with a seed recorded here, and copy the notes *by content* so that no filesystem metadata (mtime ordering, inode order) reconstructs the cell grouping.

| Blinded name | Run | Cell |
|---|---|---|
| note-01 | _(to be filled at launch)_ | |
| … | | |
| note-24 | | |

**Shuffle seed:** _(record at launch)_

Do not fill this table before the writer runs exist. Do not read it during judging. Unblind only after every primary label in `judging/results/` is written and frozen.
