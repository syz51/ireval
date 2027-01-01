# ireval

Information-retrieval evaluation with `trec_eval` semantics, and paired significance tests across runs.

- Every metric reproduces a named `trec_eval` or `ir_measures` measure. Randomized parity tests against `trec_eval` 9.0.8 and 10.0-rc3, `pytrec_eval`, `ir_measures`, and `ranx` agree to within `1.2e-16` ([docs/metrics-and-parity.md](docs/metrics-and-parity.md#parity)).
- Paired t-test, randomization (sign-flip) test, bootstrap confidence interval, Cohen's d, and Holm or Benjamini–Hochberg correction, checked against SciPy, NumPy, and statsmodels ([docs/statistics.md](docs/statistics.md)).
- Data problems that silently change conclusions are reported as `rf.finding/1` records: unjudged documents, queries missing from a run, duplicate documents, ties at a cutoff, and tied scores whose written order the ranking changes.

```sh
ireval eval qrels.txt bm25.run dense.run -m nDCG@10,AP,R@100
ireval eval -q -c --format csv qrels.txt bm25.run          # per query; missing queries score 0
ireval compare qrels.txt bm25.run dense.run hybrid.run -m nDCG@10 --seed 1
ireval check --format jsonl qrels.txt *.run               # findings only; exit 1 on errors
```

`ireval score` is an alias of `ireval eval`. Use it where a tool refuses commands that contain the word `eval`, such as Claude Code's worktree isolation. The maintainer does not use Claude and does not intend to test anything using Claude; Claude compatibility is untested, and users and contributors may use or adapt it as they see fit.

## Install

Download a prebuilt binary (Linux `x86_64`/`aarch64`, macOS Apple Silicon/Intel) and verify `SHA256SUMS` from [GitHub Releases](https://github.com/syz51/ireval/releases), or install from source with Rust 1.88 or later (edition 2024):

```sh
cargo install --git https://github.com/syz51/ireval --locked
```

From a local clone:

```sh
cargo install --path . --locked
```

> **Note:** `ireval` is not published on `crates.io` yet; install a prebuilt binary from [GitHub Releases](https://github.com/syz51/ireval/releases) or install from source with `--git` above.

## Quickstart

`ireval` auto-detects TREC whitespace files and JSON Lines (`{` starts JSON Lines), and reads project defaults from the `[ireval]` table of the nearest `research.toml` (or `--config <path>`):

```sh
# Evaluate runs with default metrics (AP, nDCG@10, P@10, R@100, RR, Bpref, counts)
ireval eval qrels.txt bm25.run dense.run

# Paired randomization test + bootstrap CI + Holm correction
ireval compare qrels.txt bm25.run dense.run hybrid.run -m nDCG@10,AP --seed 1

# Audit inputs for duplicates, unjudged top-k docs, and tie-break reordering
ireval check --format jsonl qrels.txt bm25.run dense.run
```

## Running in CI

```yaml
- name: Check IR runs
  run: |
    version="0.3.0"
    archive="ireval-${version}-x86_64-unknown-linux-gnu.tar.gz"
    mkdir -p "$RUNNER_TEMP/ireval"
    curl -fsSL -o "$RUNNER_TEMP/ireval/${archive}" "https://github.com/syz51/ireval/releases/download/v${version}/${archive}"
    curl -fsSL -o "$RUNNER_TEMP/ireval/SHA256SUMS" "https://github.com/syz51/ireval/releases/download/v${version}/SHA256SUMS"
    (cd "$RUNNER_TEMP/ireval" && sha256sum --check --ignore-missing SHA256SUMS && tar -xzf "${archive}")
    "$RUNNER_TEMP/ireval/ireval-${version}-x86_64-unknown-linux-gnu/ireval" check \
      --format jsonl qrels.txt runs/*.run
```

## Commands and exit codes

Full flags, `research.toml` keys, output schemas (`ireval.eval/1`, `ireval.compare/1`, `rf.finding/1`), and finding rules live in [docs/cli-and-schemas.md](docs/cli-and-schemas.md).

| Command | Summary |
| --- | --- |
| `ireval eval <qrels> <runs>...` (alias `score`) | Evaluate runs and emit aggregate (or `-q` per-query) metrics as `table`, `csv`, `json`, or `jsonl`. |
| `ireval compare <qrels> <baseline> <runs>...` | Paired comparison against the first run (or `--all-pairs`) with randomization/t-test, bootstrap CI, Cohen's d, and Holm/BH correction. |
| `ireval check <qrels> <runs>...` | Audit qrels and runs for data problems without printing metrics (`text` or `jsonl`). |

| Exit code | Meaning |
| --- | --- |
| `0` | Success (no finding with severity `error`). |
| `1` | At least one `error` finding (produced by `check` on duplicate documents in a run). |
| `2` | Usage, input, or I/O error (including duplicate documents under `eval`/`compare` default mode, or a run sharing no query with qrels). |

Output to a closed pipe (for example `| head`) ends quietly.

## Parity and limits

- **Offline parity suite.** `cargo test` checks 100 randomized cases (699 qrels queries, 6,542 run lines, 228 tied lists) against `trec_eval` 9.0.8 and 10.0-rc3, `pytrec_eval`, `ir_measures`, and `ranx` within `1.2e-16` (1 ulp), and checks paired statistics against SciPy 1.18.1, NumPy 2.5.4, and statsmodels 0.15.0. See [docs/metrics-and-parity.md](docs/metrics-and-parity.md#parity) and [parity/README.md](parity/README.md).
- **Score-only ranking & tie-breaking.** As in `trec_eval`, the `rank` column is ignored for ordering; ties break by `docid` descending in byte order. Tied groups whose written order changes are flagged with `tie-reorders-run`.
- **Unjudged and negative labels.** Missing qrels entries and negative labels (`trec_eval`'s "in pool but unjudged") are treated as unjudged and never relevant.
- **Documented divergences.** `ireval` sums per-query `R` for `NumRel` even under `-c` and `-l > 1`, rejects non-integer `rel` values, checks duplicates before `-M` truncation, and divides `Judged@k` by `min(k, n)` rather than `k` (`trec_eval` 10 `unj@k`). See [docs/metrics-and-parity.md](docs/metrics-and-parity.md#known-divergences-from-reference-tools).
- **Self-contained RNG and stats.** `xoshiro256++` / `SplitMix64` and all statistical routines live in-crate (`src/rng.rs`, `src/stats.rs`) so seeded results stay bit-reproducible independent of external crates.

## Documentation

- [docs/metrics-and-parity.md](docs/metrics-and-parity.md) — TREC/JSONL inputs, `trec_eval` evaluation semantics, all 17 metrics & aliases, known divergences, and parity tables.
- [docs/statistics.md](docs/statistics.md) — paired t-test, randomization test, bootstrap CIs, Holm/BH corrections, and deterministic RNG streams.
- [docs/cli-and-schemas.md](docs/cli-and-schemas.md) — full CLI flags, `research.toml` configuration, `ireval.eval/1` / `ireval.compare/1` / `rf.finding/1` schemas, and all 13 finding rules.
- [parity/README.md](parity/README.md) — fixture generators and instructions to rebuild reference `trec_eval` binaries.
- [CONTRIBUTING.md](CONTRIBUTING.md) — local setup, verification commands, and contribution conventions.
- [SECURITY.md](SECURITY.md) — vulnerability reporting and security scope.

## Development

```sh
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
```

Every pull request that changes the tool's behaviour raises the version in `Cargo.toml` and `Cargo.lock`. See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) for contribution and vulnerability-reporting guidelines.

## Licence

Licensed under either of [Apache License 2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT) at your option.
