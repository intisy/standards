# Why the registry exists

The owner of these projects ruled on 2026-12-13: "no standard should be defined in the docs, all are defined in the new
standards repo we create or if the standard is large or requires code the standards repo will link to a repo containing
the standard. The docs should only document the project". Until then his standards were spread over six places. "He" and
"his" in a definition mean this owner.

## Whom it binds

Every project of his, and nobody else: "These standards are only meant for me to follow in all my projects". To other
developers a standard is a recommendation, and no tool refuses them for not following one. His words 2026-12-04: "I
would also try to have a unified clean standards which all of my projects will use", and "these should not forced on
other developers of course. if we design all projects around clean standards as such other developers are able to follow
them much easier".

## What it prevents

Without it, each project solves the same problem its own way, so a fix in one never reaches the others. And a standard
written only as prose fails in silence, so each definition names the check that holds it, or the task that will write
one.

## What belongs here

A standard is a property of a repo that can be read off the repo: its files, its `repo.json`, its CI or its history. A
rule about how work is done (what a session reads, what comes first, how a decision is made) belongs in `intisy/docs`
`RULES.md`.
