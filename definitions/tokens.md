---
unchecked: "long-lived tokens remain in the shared CI until the provider-independent design replaces them, and nothing reports one"
task: ORG-15
---
# tokens

**No long-lived token in CI.** A job takes a short-lived token from the OIDC broker, and any long-lived token that
remains is warned about before it expires.

## Grounds

- His ruling 2026-12-04, on the measurement of the shared CI.
- The same day he ruled out a GitHub App: "i want to be completely independent from github in all my projects. this
  means the workflows should all work without github". The tokens that remain are replaced once, when that design is
  built (spisor `DECISIONS.md` rev 328, spisor S-77).
- What breaking it costs: a leaked long-lived token works until someone notices. Measured that day, one classic token
  stood in 58 places of `intisy/workflows`.
