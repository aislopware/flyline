# Notes for agents

- Bash's own symbols exist only inside Bash. A unit test that reaches one, for example by creating an `App`, fails to link; put the logic where it needs none, or use a `#[cfg(test)]` shim.
- Clickable elements are drawn with the tagged writers (`write_tagged_span`, `write_tagged_line`), which is how `get_tagged_cell` maps the mouse to an action. Layouts must survive narrow and resizing terminals.
- CI also checks `cargo fmt -- --check`, `cargo clippy --workspace --locked --all-features --all-targets -- -D warnings` and `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --locked --no-deps --document-private-items`.
- The Docker Bash tests are `docker buildx bake -f docker-bake.hcl bash-integration-tests`. `vendor/flycomp` is its own workspace with its own tests.
- When behaviour changes, update the docs, README, examples, VHS tapes and Dockerfiles that show it.
