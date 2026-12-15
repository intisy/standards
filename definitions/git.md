---
check:
  - tool: naula
    findings: [repo-file-required, repo-file-deleted]
---
# git

Everything git goes through naula, in every repo: identity, homes, layout, renames and moves.

A conforming repo carries the `repo.json` naula reads. An org makes that binding with `"adoption": "required"` in its
naula declaration. Until its org declares it, naula only notes a repo without the file (`unadopted`).

## Grounds

- His ruling 2026-12-04: everything git is naula's.
- His words 2026-11-25: "I think we should also create a unified standard for all repos to follow, so that all repos
  only ever define their name once or even only remotely", and "This way we do not have to find induvidual solutions for
  every project" (spisor `DECISIONS.md` rev 257).
- What breaking it costs: every project finds its own way to name, find and move a repo, and a rename or a change of
  host breaks whoever wrote the old name down.
