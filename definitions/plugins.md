---
unchecked: "the marketplace library and naula's provider plugins (ORG-14) are not built, so nothing can judge a repo against them"
task: ORG-13
---
# plugins

**Plugins and modules go through weivel**, in every plugin or module based application.

- The marketplace is an optional weivel library, with a default marketplace as the one hardcoded source (ORG-13).
- No git provider is compiled into naula (ORG-14).

## Grounds

- His ruling 2026-12-04.
- What breaking it costs: a second plugin system is a second contract to version and secure, and a plugin written for
  one application loads in no other.
