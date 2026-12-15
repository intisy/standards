---
unchecked: "nothing finds a download a repo makes on its own"
task: ORG-12
---
# downloads

**Every download of a file or a repo goes through `intisy/download`.** It owns transport, pinned hashes, limits and the
cache. naula builds its git work on it, and the marketplace and daukle use it for files.

## Grounds

- His ruling 2026-12-04: one secure download system, in a library of its own.
- What breaking it costs: every project carries a transport of its own, to be audited and fixed again. The review of the
  library alone found 12 defects, among them keys in header lines that followed a redirect.
