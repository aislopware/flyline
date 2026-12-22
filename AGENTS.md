# flyline

A Bash plugin in Rust that replaces readline, loaded into the user's running shell as a `cdylib`: a panic or a bad pointer kills their session.

- No panic may unwind across the C FFI boundary: wrap entry points in `catch_unwind_safe`. Keep `unsafe` blocks small and say why each is needed.
- Log with `log::` macros. `println!` is only for the output of a command the user ran: stdout is their terminal.
- Test with `cargo test --lib`. Do not run the full `cargo test` or the Docker Bash tests unless asked: they are very slow, and CI runs them. Run `cargo build --release` too, since the `#[cfg(test)]` shims hide paths from the tests.
- glibc builds must load on glibc 2.34; musl builds ship too. A new dependency needs a reason and a check for known vulnerabilities.
- `vendor/` holds forks as git subtrees: edit in place, and update as `vendor/README.md` says.

Before changing drawing code, or when a unit test fails to link, read [docs/agent-notes.md](docs/agent-notes.md).
