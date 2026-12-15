---
check:
  - tool: shared-ci
    findings: ["Refuse a tracked file the gitignore excludes"]
---
# gitignore

**No repo tracks a file its own `.gitignore` excludes.** A file tracked on purpose under an ignored path gets a `!`
negation in `.gitignore`, so the exception is written where the rule is.

The check refuses one on every branch but the default, which carries the generated README the gitignore keeps off
development.

## Grounds

- His words 2026-12-01, of a README tracked on a development branch: "instead of deleting just the readme we should
  delete all gitignored files."
- What breaking it cost: a README nobody rendered sat on `development` and drifted from the template it claimed to come
  from.
