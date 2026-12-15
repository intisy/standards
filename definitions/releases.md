---
unchecked: "releases are not signed yet, so an install has no signature to verify"
task: ORG-13
---
# releases

**A release is signed by its owner and verified on install**, the key declared in the repo's own history. Until then the
first install records the hash, and a changed hash for the same version is refused.

## Grounds

- His ruling 2026-12-04, on the measurement of the shared CI.
- What breaking it costs: a stolen publish token alone can ship a release that every install accepts.
