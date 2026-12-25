---
check:
  - tool: naula
    findings: [standard-behind, standard-unsupported, standard-missing, standard-waived, standard-lowered, standard-dropped, standard-window-closed, standard-unverifiable, standard-unresolved]
---
# versions

An implementation that is behind its standard never looks like one that is current: it is told, every time, or it is
refused.

A standard is anything other code implements or produces: a file format, a contract, a plugin api, a conformance kit, a
reusable workflow's inputs.

## Two kinds of version

| kind | form | rises when |
| --- | --- | --- |
| a standard's version | a whole number: `1`, `2`, ... | any change an implementation must follow, additive ones included; never for an editorial change |
| a release's version | `MAJOR.MINOR.PATCH` | MAJOR when anything a consumer uses changes incompatibly, including a standard it implements moving past what its consumers accept |

A standard and its implementations declare their versions in `repo.json`, in the format naula's `docs/standards.md`
defines. Raising `oldest` closes the migration window, and the change names the task that migrated the implementations.
How long the window stays open follows the number of users: a standard nobody outside its own projects uses has none,
so `oldest` rises with the version and everything moves in one change.

A consumer that has not migrated keeps working on a pinned older version until it does. The pin is temporary and names
the task that ends it.

## What a loader does

Where a runtime loads implementations, the same number travels with the artifact (daukle's plugin `api`, a weivel
plugin's manifest, a library declaration's `version`), and is required there too.

| the implementation's version | the loader |
| --- | --- |
| equal to the standard's | runs it |
| in the window | runs it and says it is outdated, naming both versions, every time |
| below `oldest`, or absent | refuses it, naming its version and the oldest accepted |
| above the standard's | refuses it and says the loader is the outdated one |

## Workflows

A reusable workflow is a standard. Its callers pin it by commit SHA, never a branch.

## What the check leaves open

naula judges the declarations in `repo.json`. A program that changed and kept the number of its last release is refused
by `released-numbers` of intisy/workflows, in the repos that call it. Nothing yet judges whether a number rose by enough,
a loader's behaviour or a workflow caller's pin; ORG-11 carries them.

## Grounds

- His ruling 2026-12-04: one version standard for every project, not only weivel's, with time to migrate. How much time,
  2026-12-23: "Depends on scale and how many users. e.g. allowing for migration now makes no sense as there are no
  users".
- His words 2026-12-05: "have we implemented or planned a version system of daukle implementations once the standard
  gets updated? if not the versioning standard has clearly failed in its job". He then ruled that every implementation
  declares its version, with no default (spisor `DECISIONS.md` rev 344). He approved the design on 2026-12-06 (rev 345).
- What breaking it costs: an outdated implementation passes for a current one. Measured 2026-12-05, daukle's plugin
  `api` was optional and an older one was accepted in silence, and a weivel language was judged against whatever kit
  commit it pinned, with nothing saying a newer one existed.
