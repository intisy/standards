---
unchecked: "daukle does not replace npm, Gradle and CMake yet, so no repo can conform; its migrators come first"
task: D-140
---
# builds

**Builds and publishing go through daukle**, in every repo, once it replaces npm, Gradle and CMake. Publishing stays
halted until then.

## Grounds

- His ruling 2026-12-04. Publishing has been halted since 2026-10-27, in his words: "I also want to halt all of the
  publishing for now, until we have daukle ready to be used as a replacement inside of every single repo" (spisor
  `DECISIONS.md` rev 137).
- The repos move in the migration programme (ORG-16), with the migrators daukle builds (D-140).
- What breaking it costs: each repo builds its own way, so a fix to one build never reaches the others, and a release
  made before the move is one more thing to migrate.
