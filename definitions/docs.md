---
check:
  - tool: tarn
    findings: [version-missing, version-old, version-unknown]
---
# docs

Every repo's docs follow tarn. tarn's `docs/definitions/` says what a docs tree may hold, and `tarn check` refuses a
tree that breaks it.

The findings above are those that say a repo is not on tarn, or not on its current version. Every other refusal of
`tarn check` holds this standard too.

## Grounds

- His ruling 2026-12-04: docs are tarn's, in every repo.
- His words 2026-11-11: "the docs repos should have hierarchy just like the orgs, each layer adding more information to
  the whole" (`intisy/docs` `FAQ.md` 1).
- What breaking it costs: a reader has to learn each repo's own arrangement before finding an answer, and docs nothing
  checks drift from the code without anyone being told.
