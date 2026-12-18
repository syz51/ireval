## What and why

<!-- The change, the reason for it, and the issue it closes (Closes #...). -->

## Checklist

- [ ] `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings`, and `cargo test --locked` pass.
- [ ] Version in `Cargo.toml` and `Cargo.lock` is raised if the tool's behavior changed.
- [ ] Unit tests, CLI tests (`tests/cli.rs`), or parity tests (`tests/parity.rs`, `tests/stats_parity.rs`) cover the changed behavior.
- [ ] Output schemas (`ireval.eval/1`, `ireval.compare/1`, `rf.finding/1`) remain backward compatible within major version 1.
- [ ] Seeded RNG streams and `trec_eval` semantics remain unchanged unless explicitly intended and documented.
