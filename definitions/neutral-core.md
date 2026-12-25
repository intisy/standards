---
check:
  - tool: neutral-core
    findings: ["more than on main", "is offered anew, and nothing says who uses it", "stands on its own layer", "cannot be read", "holds a NUL byte"]
---
# neutral-core

**A core repo neither names one company, application, tool, format or plugin above it, nor holds behaviour only one of
them uses, even when its name comes in as data.** Such code belongs to the plugin or loader it serves; what two
unrelated ones need may move down. Tests and examples use invented names.

It binds the core repos alone: those marked `core` in `layers.txt`. That list, the names and the answers stand in
`intisy/workflows` under `.github/actions/neutral-core`, beside the check, and are never copied into a core repo.

## What the check refuses

Every change is compared with the repo's own `main`.

- one more of any listed name than `main` holds, wherever in the tree, paths and tests included. So a file may be moved
  or split, and a name that left `main` does not come back
- a function or an operation in a public header, a contract, operation, member or entry in a text of contracts
  (`.contracts`) whatever language the library is written in, a contract in `library.json`, or a member read from a
  loader's declaration, that `main` does not offer and for which `answers.txt` names no two users. Each is a file that
  names it, in two repos that serve different things. A new contract is answered once for everything in it, a new table
  once for all its operations
- a dependency in `repo.json` on a repo of a layer above, or on one in no layer
- a changed file it cannot read, or a source with a NUL byte

A daily run judges `development` and `main` of every core repo by the outcome, whatever the repo's own workflows say.

## What the check leaves open

It is there for haste, not for a forger. It cannot tell whether the two users really need the thing, and it does not see

- behaviour of one user inside a function that exists already, or a new parameter of a known operation
- a new field of a struct or a new entry of an enum in a C header, while no text of contracts in the repo describes it, nor
  the structs and enums the first text of a known contract brings
- a text that is written while building and not committed, one that begins with a byte order mark, or what
  follows a NUL byte in one whose name does not end with `.contracts`
- a table some contract takes from another, where `library.json` states a `description` before the id it belongs to
- a table that is said to be copied from a contract the repo does not know, or one in a C header that some contract now
  takes for its own
- a member read outside the listed files, or a repo whose headers `layers.txt` does not list
- a name missing from the list or put together at run time

So a review of a change to a core repo answers these three in writing, under the heading `Neutral core`,
and a change whose review lacks them does not land:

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
