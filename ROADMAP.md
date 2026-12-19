# Review dependency edits before touching the manifest

When joining a project, a maintainer wants to see which imports imply a
manifest change before letting a tool rewrite shared dependencies.

## v0.2.0

Honor `cargo autodd --dry-run update` as well as `cargo autodd --dry-run`.
Apply configured exclusions in both flows. A preview must leave Cargo.toml
byte-for-byte identical and skip the update and verification steps.

## Next

Distinguish a new direct dependency from one inherited through the workspace.
Start with a renamed dependency and a dev-only import. Report the source
location behind each proposal. Offer removals only after accounting for
features, examples and build scripts.
