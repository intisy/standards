---
check:
  - tool: neutral-core
    findings: ["its path holds", "names, and are recorded", "offers, and nothing says who uses it", "was raised", "stands on its own layer", "its promotion does not wait"]
---
# neutral-core

**A core repo neither names one company, application, tool, format or plugin above it, nor holds behaviour only one of
them uses, even when its name comes in as data.** Such code belongs to the plugin or loader it serves; what two
unrelated ones need may move down. Tests and examples use invented names.

It binds the core repos alone: those marked `core` in `layers.txt`. That list and the list of names, `names.txt`, stand
in `intisy/workflows` under `.github/actions/neutral-core`, beside the check, and are never copied into a core repo.

## What the check refuses

- a name of the list anywhere in the tree, beyond what the repo's `neutral-core.txt` records; that record only shrinks
- a function in a public header, or a member read from a loader's declaration, that is new and has no `used` line
  naming two users that share nothing
- a dependency in `repo.json` on a repo of a layer above, or on one in no layer
- a promotion to `main` that does not wait for the check

## What the check leaves open

It cannot tell whether two named users are real or related, and it does not see behaviour of one user inside a function
that exists already, in a new field of a struct, or in a repo with no C header; a name missing from the list; or a name
put together at run time. So a review of a change to a core repo answers these three in writing, under the heading
`Neutral core`, and a change whose review lacks them does not land:

1. **Who else uses each thing this adds or widens?** Name a second user that shares nothing with the first, or say
   "none", and then it moves to the one it serves.
2. **Which rule, number, order or special case here comes from how one application, vendor or format behaves?** Name
   the line, or say how it was looked for.
3. **Would a stranger's plugin that knows none of today's vendors get the same from this, without a change here?**

## Grounds

- His words 2026-12-24: "we have to remove it and ensure that it doesnt happen again, by whatever means necessary"
  (spisor `DECISIONS.md` rev 403).
- What breaking it costs: that one has a privilege no stranger's plugin can have. A word search alone did not hold it:
  about 5,050 lines of one application's behaviour stood in `spisor/library` under neutral names.
