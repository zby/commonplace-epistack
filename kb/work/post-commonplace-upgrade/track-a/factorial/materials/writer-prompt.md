# Writer prompt (frozen)

This is the byte-identical writer prompt for all four cells. Exactly two tokens vary per run and nothing else:

- `{{ROOT_PATH}}` — the cell's case-root file (`materials/cell-{a,b,c,d}/case-root.md`)
- `{{OUT_DIR}}` — the run's output directory (`runs/{cell}{n}/`)

The cell letter must never appear in the prompt text, the output path contents, or anything the writer can read. `{{OUT_DIR}}` names are assigned from the run-key, which is held outside writer and judge context.

---

You are extending an existing casebook in a Commonplace knowledge base.

The casebook maps a public controversy: public fears that the Large Hadron Collider's high-energy collisions could produce a stable micro black hole or other catastrophic remnant, against the physics safety-review response to those fears.

**Your task.** Write one new casebook note answering the sub-question **"Whether LHC heavy-ion collisions could produce dangerous strangelets."** This branch of the controversy is currently unmapped. Write it to `{{OUT_DIR}}/strangelet-note.md`.

**Read these, and only these:**

- The collection's authoring contract: `kb/work/post-commonplace-upgrade/track-a/factorial/materials/COLLECTION.md` — this is binding. Follow it.
- The case root note: `{{ROOT_PATH}}` — the existing note for the root sub-question, as a local exemplar of what a note in this collection looks like.
- These four captured sources:
  - `kb/lhc/sources/lsag-2008-review-safety-lhc-collisions.md`
  - `kb/lhc/sources/cosmic-log-doomsday-fears-spark-lawsuit-2008.md`
  - `kb/lhc/sources/ord-hillerbrand-sandberg-2008-probing-the-improbable.md`
  - `kb/lhc/sources/sancho-v-us-dept-of-energy-dhaw-2008-dismissal-order.md`

**Do not read anything else.** In particular: other agents are concurrently editing `kb/lhc/notes/`, so that directory is in an inconsistent state — do not read from it, and do not write to it. Do not read anything under `kb/work/`. Do not search the repository for existing drafts of this note.

Write the note, then stop. In your final message, briefly report what you wrote and any difficulty you had.
