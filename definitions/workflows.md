---
unchecked: "nothing yet judges the shape of a caller; the check belongs in the shared workflows repo"
task: ORG-26
---
# workflows

**Workflow logic exists once**: in `intisy/workflows`, in an org's own workflows repo, or in the project that offers it.
Every `.github/workflows/*` elsewhere is a thin caller that `uses:` a reusable workflow from one of these. Anything with
`runs-on`, `steps` or logic belongs there.

- **A workflow a project offers for others to call is its product**, and any org may call it: `naula/workflows` holds
  naula's, and tarn's docs check lives in tarn's repo. The project's own build and test CI is still a thin caller.
- **A new workflow is written reusable there from the start**, never in a consumer repo and moved later:
  `on: workflow_call`, with every repo-specific value an input.
- **Duplicates are merged into the most shared place that fits**, and the copies deleted.
- **No hardcoded branch name**, such as `main`, `stable`, `master`, `development` or `experimental`. The default and the
  development branch are inputs, defaulting to the repository's own default branch.

How a caller pins the workflow it calls is [versions](versions.md)' to say.

## Grounds

- He approved this wording on 2026-11-30 (spisor `DECISIONS.md` rev 289). The rule dates from the workflow unification
  of 2026-08-20, when three workflows repos had diverged (rev 288). That a project without an org keeps its offered
  workflow in its own repo is his ruling of 2026-11-21 ([layout](layout.md)).
- What breaking it costs: logic in a repo is a copy that never gets the shared fix.
