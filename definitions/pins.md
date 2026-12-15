---
unchecked: "the shared workflows refuse a floating pin of their own, and nothing judges the repos that call them"
task: ORG-15
---
# pins

- **Everything external is pinned immutably**: a GitHub Action by commit SHA, a container image by digest, a downloaded
  tool by a hash committed beside the pin, never one fetched from the same release. An update is a visible pin bump.
- **No implicit install**: Bun runs with `--no-install`, npm only as `npm ci` against a committed lockfile, and nothing
  resolves "latest".
- **Toolchains and runners are pinned to exact versions**, moved by pin bumps like any dependency.

## Grounds

- His ruling 2026-12-04, on the measurement of the shared CI.
- A caller may still name a major version of a toolchain: the shared workflow maps it to one exact, hashed version in
  its own pin table, so one visible bump moves every repo (spisor `DECISIONS.md` rev 327).
- What breaking it costs: whoever can move a tag, or replace a release together with its checksum, runs code in every
  repo's CI. Measured that day, `intisy/workflows` used 74 third-party actions by movable tag and none by SHA, and
  checked CMake and Rust against a checksum fetched from the same release.
