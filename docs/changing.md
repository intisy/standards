# Changing a standard

The members of `repo.json` named here are naula's, defined in its `docs/standards.md`.

## Add one

1. Write `definitions/<name>.md` (see [definition.md](definition.md)).
2. Add its line to `definitions/README.md`.
3. Add it to `standards` in `repo.json`, with `version` and `oldest` at 1. A standard held in another repo is declared
   there instead, and its definition carries a `link`.

## Change one

Raise `version` with every change a repo must follow, an addition included, and never for a change of wording. Raise
`oldest` once every repo has moved, and name the task that moved them.

## When this repo implements itself

This repo does not implement its own standards yet (ORG-26). Once its `implements` names its own id, every change to a
standard carries two halves in one push: the entry in `standards` and this repo's own item of it.

- **Raise**: raise `version` in both. The entry raised alone is refused on the working branch as `standard-behind`.
- **Add**: add the entry and the item. A `required` entry without its item is refused there as `standard-missing`.
- **Retire**: set `retired` on the entry and delete the item. The entry itself is deleted in a later push, since only an
  entry already retired may go.

This needs a naula that judges a repo's own item against the change carrying it. `naula/workflows` must pin one before
`implements` is written here: an older one judges the item against the tip already pushed and refuses the raise.

## Require one

`required` is set in the change that gives the standard a check that runs. A required standard nothing verifies is prose
again.

## Rename or retire one

A rename is a new name and a retired old one. To retire a standard, set `retired` to the task that withdraws it: every
repo still naming it is then refused. Only a retired entry may be deleted, and its definition and its line in
`definitions/README.md` go with it.
