## What this is

The standards every project here follows, one definition file each. A definition says what a conforming repo looks like,
why, and which check holds it. A standard is a property of a repo that can be read off the repo: its files, its
`repo.json`, its CI or its history.

`repo.json` names each standard with its version. A repo that follows one says so in its own `repo.json`, and
`naula check` refuses it once it falls behind. A check a definition names runs where the repo's own workflows already call
that tool. CI here checks the definitions themselves.

## What this is not

It holds no rule about how work is done, and no program: a definition names a tool by a word, and nothing from here is
ever run. It binds the projects of one owner. Nobody else has to follow it.

## Where to read on

[definitions/README.md](definitions/README.md) lists every standard in one line. [docs/README.md](docs/README.md) says
how a definition is written and how a standard is added, versioned and retired.
