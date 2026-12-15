---
unchecked: "no tool reads these rules off a repo; naula already holds by construction the part of the layout it derives"
task: ORG-26
---
# layout

1. **A repo's path is `<family>/<repo>` or `<family>/<project>/<repo>`.** A folder's children are all repos or all
   projects, never mixed. Beside them stand only `docs`, `archive` and what naula keeps there for itself.
   A repo here is a git repository not inside another one; submodules and `siblings/` checkouts belong to the repo
   holding them.
2. **A family exists when projects share code or an identity.** It is added rarely; a new application never adds
   one.
3. **A project is what ships or changes together.** It is never a language, a kind or a state.
4. **No living file holds the root path.** Living docs use root-relative paths such as `spisor/docs/RULES.md`. Code,
   scripts and tests derive paths from their own location. Records stay as written, and archived repos are not bound.
5. **Every repo states its purpose in one sentence**, the `description` in its `repo.json`. Where its org declares
   projects, exactly one of its `topics` names the project it belongs to.
6. **A project without an org is one repo.** Its code, its docs and any reusable workflow it offers live in that repo.
   The task, spec and plans stay in the org's docs repo. A project that outgrows one repo gets an org.

## Grounds

- **Rules 1 to 5.** His words 2026-11-09: "i have tried this many times already and it never worked out properly. this
  should be the final sweep". Each earlier scheme put a changing fact (a language, a kind, an owner) into the folder
  path, so each change meant moving folders or leaving the tree wrong, and nothing detected a repo in the wrong place.
  The path therefore holds only what almost never changes. The one state in a path is `archive`, deliberately: it
  happens once per repo, one way, and keeps the working list readable.
- **Rule 4.** The root folder can be renamed. Measured 2026-11-09, 557 tracked files named it.
- **Rule 5.** His words 2026-11-09: "i should be able to just take a look at the docs and know what the purpose of lets
  say the forebay/contracts or session-host is supposed to be instead of just guessing, looking at the code or asking".
- **Rule 6.** His words 2026-11-21, naming tarn: "a project should try to be fully contained in a single repo if it does
  not have a org." Splitting it across repos makes one project two things to version and keep in step. Plans stay with
  the org, which keeps them out of a public repo.
