# Contributing to ireval

Thanks for helping. The project is pre-1.0, so open an issue before starting anything larger
than a focused fix so we can agree on the approach first.

## Set up

You need Rust 1.88 or later (`rustup` installs the stable toolchain).

```sh
git clone https://github.com/syz51/ireval
cd ireval
cargo test --locked
```

Inspect the CLI without writing into the repository checkout:

```sh
cargo run -- --help
cargo run -- eval --help
cargo run -- compare --help
```

Or run a scratch evaluation and paired comparison in a temporary directory:

```sh
bin="$PWD/target/debug/ireval"
cargo build --bin ireval
tmp="$(mktemp -d)"
cat > "$tmp/qrels.txt" <<'EOF'
q1 0 d1 2
q1 0 d2 0
q2 0 d3 1
EOF
cat > "$tmp/bm25.run" <<'EOF'
q1 Q0 d2 1 2.0 bm25
q1 Q0 d1 2 1.0 bm25
q2 Q0 d3 1 1.5 bm25
EOF
cat > "$tmp/dense.run" <<'EOF'
q1 Q0 d1 1 2.5 dense
q1 Q0 d2 2 0.5 dense
q2 Q0 d3 1 1.8 dense
EOF
"$bin" eval "$tmp/qrels.txt" "$tmp/bm25.run" "$tmp/dense.run" -m nDCG@10,AP,R@100
"$bin" compare "$tmp/qrels.txt" "$tmp/bm25.run" "$tmp/dense.run" -m nDCG@10 --seed 1
"$bin" check --format jsonl "$tmp/qrels.txt" "$tmp/bm25.run" "$tmp/dense.run"
rm -rf "$tmp"
```

## Before you push

Run the checks in [README.md](README.md#development):

```sh
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
```

CI runs these checks on stable Rust and runs `cargo test --locked` on the MSRV (`1.88.0`) on
every pull request.

## Conventions

- Every pull request that changes the tool's behaviour raises the version in `Cargo.toml` and
  `Cargo.lock`.
- Keep `trec_eval` semantics intact and verify every metric or statistical change against the
  parity suites (`tests/parity.rs` and `tests/stats_parity.rs`). See
  [parity/README.md](parity/README.md) when regenerating reference fixtures.
- Keep the random-number generator (`src/rng.rs`) and statistical routines deterministic and
  self-contained so seeded results reproduce across versions.
- Add unit tests in `src/` or integration tests in `tests/` for every behaviour change or
  bug fix.
- Keep `ireval.eval/1`, `ireval.compare/1`, and `rf.finding/1` backward compatible within
  major version 1 (see [docs/cli-and-schemas.md](docs/cli-and-schemas.md)).
