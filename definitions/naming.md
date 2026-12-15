---
check:
  - tool: naula
    findings: [name-not-lowercase-words, name-role, name-abbreviation, name-retired, name-shared-only, name-taken, name-taken-in-parent, project-ambiguous, shared-depends-on-application]
---
# naming

A repo's name satisfies the `naming` its org declares to naula. The word lists (abbreviations, retired names, role
words, shared names) belong in the top org's declaration, which every org below it inherits. They are never copied
here. Until that declaration states them, naula enforces none of them; the lists to declare are in `intisy/docs`
`specs/2026-11-25-naula-design.md` section 8.2.

## The two kinds of name

| Kind | Used for | Rule |
|---|---|---|
| **Coined** | A family or an application: `spisor`, `forebay`, `weivel` | Opaque, chosen by him, per `intisy/docs` `NAME-PREFERENCES.md`. An agent may propose, never decide |
| **Descriptive** | Everything else | Built by the rules below, so nobody has to choose |

## Descriptive names

A repo is named `<subject>-<role>`, lowercase with hyphens, subject first and role last: `anthropic-translator`. A bare
role word (`library`, `host`, `docs`) belongs to `shared`; an application's own is `<application>-<role>`, such as
`forebay-library`. An application with an org of its own may give its repos role-only names, since the org already says
whose they are (his ruling 2026-11-29, humno first). Inside its code the application's name still applies.

These groups have a form of their own:

| Group | Form | Example |
|---|---|---|
| Capabilities | the capability id with hyphens | `api-http`, `storage-object` |
| Backends | `<capability>-backend-<name>` | `storage-backend-local` |
| References | `<thing>-stub` | `provider-stub` |
| Anything without a role word | a noun saying what it does | `token-broker` |

**A vendor or application name appears only in a repo written for it**, never in `shared`.

## The forms a name takes

A repo's import name (`importName` in its `repo.json`, or its `name` where that is left out) is also its plugin id,
library id, bundle id and Gradle root project, unchanged. A rename of the repo does not change them. An archived repo
is not renamed.

| Thing | Form | Example |
|---|---|---|
| npm package | `@<application or spisor>/<import name>` | `@spisor/host` |
| Program | `spisor-<noun>`, or `<application>-<noun>` | `spisor-host`, `spisor-boot` |
| Short command | the application's choice | |
| C symbol | library name with underscores, then the function | `forebay_library_release` |
| Java package | `com.spisor.<capability>` | `com.spisor.api.http` |
| Capability id | dotted, from general to specific | `storage.backend.local` |
| Environment variable | `SPISOR_*` shared, `<APPLICATION>_*` an application's | `SPISOR_HOME` |

Inside code, each language keeps its own convention, with no abbreviations.

## What the check leaves open

naula judges a repo's name against the org's lists. Whether a name is coined or descriptive, the three forms above that
have no role word, a vendor's name in `shared`, the ids that repeat the import name, the table of forms and the names
inside code are held by review alone.

## Grounds

- Approved by him 2026-11-10, for every org present and future.
- His words 2026-11-09: "We are missing so many systems to unify everything".
- What breaking it costs: a name that has to be guessed has to be looked up, and a wrong one is paid for by renaming
  the repo and everything that names it in one matched set.
