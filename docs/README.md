This repo is the registry of the standards its owner's projects follow: it names each one, defines it in one file, and says which check holds it. It owns the definitions in `definitions/` and the version of each in `repo.json`. It runs nothing: naula judges what a repo declares. The `standards` job in the test workflow of `intisy/workflows` checks the definitions here, and runs in no other repo. Rules about how work is done are not here; they stay in `intisy/docs`.

- [why.md](why.md) - why the registry exists, whom it binds, and what belongs in it
- [definition.md](definition.md) - the parts of a definition file, and what a program reads from it
- [changing.md](changing.md) - how a standard is added, versioned, required, renamed and retired
