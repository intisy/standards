---
unchecked: "nothing yet judges the shape of a caller; the check belongs in the shared workflows repo"
task: ORG-26
---
# workflows

**Every `.github/workflows/*` is a thin caller that `uses:` a reusable workflow**, in the org's own workflows repo or
`intisy/workflows`, no other. Anything with `runs-on`, `steps` or logic belongs there.

- **A new workflow is written reusable there from the start**, never in a consumer repo and moved later:
  `on: workflow_call`, with every repo-specific value an input.
- **Duplicates are merged**: inside one org into one workflow, across orgs into `intisy/workflows`, the copies deleted.
- **No hardcoded branch name**, such as `main`, `stable`, `master`, `development` or `experimental`. The default and the
  development branch are inputs, defaulting to the repository's own default branch.

The one exception is a reusable workflow that is a project's product, offered for others to call, such as tarn's docs
check. It lives in that project's repo. The project's own build and test CI is still a thin caller.

How a caller pins the workflow it calls is [versions](versions.md)' to say.

## Grounds

- A standing cross-org rule, written down by 2026-11-11. The exception came with his ruling of 2026-11-21 that a project
  without an org is one repo ([layout](layout.md)).
- What breaking it costs: logic in a repo is a copy that never gets the shared fix.
