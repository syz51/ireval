# CLI reference, configuration, and schemas

## Commands and options

### Global options

| Option | Meaning |
| --- | --- |
| `--config <CONFIG>` | Path to `research.toml` (default: search upward from the current directory) |
| `-h`, `--help` | Print help |
| `-V`, `--version` | Print version |

### Common options (`eval` / `score`, `compare`, `check`)

`ireval score` is an alias of `ireval eval`. Use it where a tool refuses commands that contain the word `eval`, such as Claude Code's worktree isolation. The maintainer does not use Claude and does not intend to test anything using Claude; Claude compatibility is untested, and users and contributors may use or adapt it as they see fit.

| Argument / Option | Default | Meaning |
| --- | --- | --- |
| `<QRELS>` | required | Relevance judgments (TREC qrels or JSON Lines) |
| `<RUNS>...` | required | Run files (TREC or JSON Lines); `compare` requires at least two (first is baseline) |
| `-m`, `--metric <METRICS>` | config / default set | Metric(s), repeatable or comma-separated (e.g. `-m nDCG@10,AP`). Required for `compare` unless set in `[ireval] metrics`. |
| `-l`, `--relevance-level <RELEVANCE_LEVEL>` | `1` | Minimum label counted as relevant (`trec_eval -l`) |
| `--missing <MISSING>` | `skip` | Queries in the qrels but not in a run: `skip` (`trec_eval` default) or `zero` (`trec_eval -c`) |
| `-c` | off | Shorthand for `--missing zero` (`trec_eval -c`); conflicts with `--missing` |
| `-M`, `--max-docs <MAX_DOCS>` | none | Only the top N documents of each ranking count (`trec_eval -M`; must be positive) |
| `--duplicates <DUPLICATES>` | `error` | Duplicate `(qid, docid)` in a run: `error` (refuse as `trec_eval`) or `first` (keep higher-ranked copy). `check` always inspects runs in `first` mode and escalates all `run-duplicate-doc` findings to `error`. |
| `--qrels-format <QRELS_FORMAT>` | `auto` | Input format override for qrels: `auto`, `trec`, or `jsonl` |
| `--run-format <RUN_FORMAT>` | `auto` | Input format override for runs: `auto`, `trec`, or `jsonl` |
| `--unjudged-k <UNJUDGED_K>` | `10` | Depth for the `unjudged-in-top-k` warning (must be positive) |
| `--unjudged-threshold <UNJUDGED_THRESHOLD>` | `0.1` | Warn when a query's unjudged fraction in the top k exceeds this (in `[0, 1]`) |

### `eval` (alias `score`) options

| Option | Default | Meaning |
| --- | --- | --- |
| `-q`, `--per-query` | off | Print a value for every query as well as the aggregate (`trec_eval -q`) |
| `--format <FORMAT>` | `table` | Output format: `table`, `csv`, `json`, or `jsonl` |
| `--precision <PRECISION>` | `4` | Decimal places in table output (CSV and JSON print full precision) |

### `compare` options

| Option | Default | Meaning |
| --- | --- | --- |
| `--all-pairs` | off | Compare every pair of runs instead of each run against the first |
| `--test <TEST>` | `randomization` | Primary test whose p-value is corrected and decides significance: `randomization` or `t` |
| `--correction <CORRECTION>` | `holm` | Multiple-comparison correction across all comparisons in this invocation: `holm`, `bh`, or `none` |
| `--seed <SEED>` | `0` | Seed for the randomization test and bootstrap |
| `--trials <TRIALS>` | `10000` | Randomization trials (exact enumeration when `2^m ≤ trials`; must be positive) |
| `--bootstrap <BOOTSTRAP>` | `10000` | Bootstrap resamples (must be positive) |
| `--confidence <CONFIDENCE>` | `0.95` | Bootstrap interval coverage (in `(0, 1)`) |
| `--alpha <ALPHA>` | `0.05` | Significance level for adjusted p-values (in `(0, 1]`) |
| `--min-queries <MIN_QUERIES>` | `20` | Warn (`small-sample`) when a comparison has fewer paired queries than this |
| `--format <FORMAT>` | `table` | Output format: `table`, `csv`, `json`, or `jsonl` |
| `--precision <PRECISION>` | `4` | Decimal places in table output (CSV and JSON print full precision) |

### `check` options

| Option | Default | Meaning |
| --- | --- | --- |
| `--format <FORMAT>` | `text` | Output format: `text` or `jsonl` |

## Output formats and exit codes

- `eval`: `--format table` (default), `csv`, `json` or `jsonl`, with `-q/--per-query` for values per query.
- `compare`: the same formats.
- `check`: `text` or `jsonl`.
- Tables round to `--precision` (default 4) places. CSV and JSON print full precision, which round-trips.
- In table and CSV formats, findings go to standard error.
- `json` embeds findings in the document.
- `jsonl` writes only `rf.finding/1` records. Metric values become `info` findings with rule `measurement`, and comparisons rule `comparison`.

Output to a closed pipe (for example `| head`) ends quietly. Exit codes: `0` on success, `1` when a finding has severity `error` (only `check` produces these), and `2` for usage, input or I/O errors.

## Schemas

### `ireval.eval/1` (`eval --format json`)

Top-level object fields:

- `schema`: `"ireval.eval/1"`
- `settings`: `{ ireval_version, qrels, relevance_level, missing, max_docs, tie_break }`
- `metrics`: ordered list of canonical metric names
- `runs`: array of `{ name, path, tag, aggregate, per_query? }` (with `per_query` entries `{ qid, missing_from_run, values }` when `-q/--per-query` is passed; metric keys preserve requested order)
- `findings`: array of `rf.finding/1` records

### `ireval.compare/1` (`compare --format json`)

Top-level object fields:

- `schema`: `"ireval.compare/1"`
- `settings`: `eval` settings plus `{ test, correction, seed, trials, bootstrap, confidence, alpha, rng }`
- `runs`: array of `{ name, path, tag }`
- `comparisons`: array of `{ metric, a, b, n, mean_a, mean_b, diff, ci_low, ci_high, cohens_d, t, df, p_t, p_randomization, randomization_method, randomization_samples, p_adjusted, significant }` (non-finite numbers serialize as `null`)
- `findings`: array of `rf.finding/1` records

### `rf.finding/1` (`--format jsonl` and embedded `findings`)

Each finding record carries: `schema` (`"rf.finding/1"`), `tool` (`"ireval"`), `rule`, `severity` (`"info"`, `"warn"`, or `"error"`), `subject`, `message`, `evidence` (array of `{ path, locator }`), optional `data`, and `at` (UTC RFC 3339 timestamp).

Paths in findings are relative to the directory of `research.toml` when they lie inside it. `SOURCE_DATE_EPOCH` (integer seconds) fixes the `at` timestamp; a malformed value is a usage error.

## Findings

| Rule | Severity | Meaning |
| --- | --- | --- |
| `query-missing-from-run` | warn | Qrels queries absent from a run, and how they were treated (`skip` or `zero`) |
| `query-not-in-qrels` | info | Run queries with no judgments (ignored) |
| `query-without-relevant` | info | Qrels queries with no document at the relevance level (still averaged) |
| `unjudged-in-top-k` | warn | Queries whose unjudged fraction in the top `--unjudged-k` (10) exceeds `--unjudged-threshold` (0.1) |
| `tie-at-cutoff` | warn or info | The documents at ranks k and k+1 have the same score, for a cutoff k in use. Severity is warn when the tied documents have different judgments, because then the docid tie-break decides the metric value. |
| `tie-reorders-run` | warn or info | Documents with the same score are written in an order, by integer rank or else by line, that the docid tie-break changes. Only the documents within `-M` are compared. Severity is warn when a reordered group has different judgments, because then the tie-break, not the written order, decides the metric value. The finding counts the queries and groups and names the first group. |
| `run-duplicate-doc` | warn (`eval --duplicates first`, or a query without judgments in `eval`/`compare`), error (`check`) | A document listed more than once for a query |
| `comparison-queries-differ` | warn | Queries left out of a paired comparison because one run lacks them |
| `small-sample` | warn | A comparison uses fewer than `--min-queries` queries |
| `zero-variance` | warn | All paired differences are equal (to within relative 1e-9), so t and d are undefined or infinite |
| `query-named-all` | warn | The qrels contain a query with id `all`, which collides with the aggregate row of `trec_eval`-style output |
| `measurement`, `comparison` | info | Values in `jsonl` output |

## Configuration

`ireval` reads defaults from the `[ireval]` table of the nearest `research.toml`, searching upward from the current directory, or from `--config <path>`. Flags override the table, and unknown keys are reported on standard error and otherwise ignored. Known keys are validated when the file is read: an unknown `missing`, `test` or `correction` value, or an empty `metrics` list, is an error.

```toml
[ireval]
metrics = ["nDCG@10", "AP", "P", "R"]   # P and R expand over cutoffs
cutoffs = [10, 100]
relevance_level = 1
missing = "skip"            # or "zero" (trec_eval -c)
max_docs = 1000             # trec_eval -M
test = "randomization"      # or "t"
correction = "holm"         # or "bh", "none"
seed = 20261107
trials = 10000
bootstrap = 10000
confidence = 0.95
alpha = 0.05
min_queries = 20
unjudged_k = 10
unjudged_threshold = 0.1
```

## Dependencies

- `clap`: command line.
- `serde`, `serde_json` (with `preserve_order`, so JSON keeps metric order) and `toml`: input and output formats and `research.toml`.

The random-number generator and the statistical functions are implemented in this crate. Each is a few dozen lines, and owning them pins seeded results to a documented algorithm independent of other crates' release choices.
