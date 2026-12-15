# A definition file

One standard is one file, `definitions/<name>.md`, named as in `repo.json`. It holds the rule, short, and under
`## Grounds` the words and date it rests on and what breaking it costs.

Three facts live in three places, each written once:

| Fact | Place |
|---|---|
| the version, and whether the standard is required | `repo.json` |
| the one-line summary | `definitions/README.md` |
| everything else | the definition |

## Its front matter

Only a program reads it, as plain data. A value stands on one line, in quotes where it holds a colon.

- `check` lists the tools that hold the standard. Each `tool` is a word the shared CI knows. Its `findings` tell a reader
  which refusals matter, and nothing filters on them.
- `unchecked` and `task` stand instead of `check` while nothing holds the standard: the reason, and the task that will
  write the check. Every run of the registry check reports them.
- `link` (`id`, `at` and `path`) names the repo that holds a standard too large for one page, or one that needs code.
  That repo declares the standard and its version in its own `repo.json`.

What a word runs is decided in the tool table of `intisy/workflows`, `.github/actions/standards/tools.json`. Nothing
from this repo is executed, so reading it at its tip is safe.

Where a rule depends on data a tool reads, the definition says where that data is declared and never copies it.
