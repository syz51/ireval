# Comparing runs and significance tests

`ireval compare qrels A B [C …] -m METRIC…` compares each run against the first run. `--all-pairs` compares every pair instead. For each metric and pair, the paired sample is the per-query values on the queries evaluated for both runs, and `d = b − a` per query.

## Statistical outputs

| Output | Definition | Checked against |
| --- | --- | --- |
| `diff` | `mean(d)` | NumPy |
| `cohens_d` | `mean(d) / sd(d)` with `n − 1` (d_z, Cohen's d for paired samples). Undefined (null) when the differences are constant (see `zero-variance`). | NumPy |
| `t`, `p_t` | Paired t-test, two-sided, `n − 1` degrees of freedom. `p = I_{ν/(ν+t²)}(ν/2, 1/2)` (regularized incomplete beta, Lentz continued fraction, Lanczos `ln Γ`). Constant non-zero differences give `t = ±∞, p = 0`, as in SciPy; differences count as constant when their range is at most 1e-9 times their largest magnitude, so binary rounding noise does not produce a huge finite t. | `scipy.stats.ttest_rel`, `scipy.stats.t.sf`: relative error ≤ 3.2e-12 on the distribution grid |
| `p_randomization` | Two-sided sign-flip test of `S = Σ d`. An assignment counts when `\|S*\| ≥ \|S\| − 1e-9·Σ\|d\|`; this tolerance absorbs binary rounding, so 0.1 − 0.2 + 0.2 − 0.1 ties with 0. Zero differences are dropped. With `m` non-zero differences and `2^m ≤ --trials`, all assignments are enumerated (exact). Otherwise `--trials` random assignments give `p = (1 + hits)/(1 + trials)`. | Exact rational enumeration (39 fixtures). `scipy.stats.permutation_test` exact (38 of 39 equal; the other is a binary-rounding tie SciPy misses) and Monte Carlo (within 5 standard errors). |
| `ci_low`, `ci_high` | Paired percentile bootstrap: `--bootstrap` resamples of the queries with replacement. The interval is given by the `(1 ± confidence)/2` quantiles of the resampled means, interpolated linearly (type 7). | `scipy.stats.bootstrap(method="percentile")`, within Monte Carlo error; `numpy.quantile` exactly |
| `p_adjusted` | The primary test's p-value (`--test randomization` (default) or `t`), corrected across all comparisons of the invocation (every metric and pair): `--correction holm` (default), `bh` or `none`. | `statsmodels` `multipletests` `holm` and `fdr_bh` |
| `significant` | `p_adjusted ≤ --alpha` (default 0.05) | |

## Deterministic RNG and defaults

Random numbers come from xoshiro256++ seeded by SplitMix64; both are implemented in `src/rng.rs` and tested against the reference C code. Each comparison draws from its own stream, seeded with `splitmix64(seed ^ fnv1a(fnv1a(metric, paired qids and values), test))`. The stream depends only on the metric and the paired data, not on file names or on the other runs of the invocation, so renaming a run or adding a third one leaves a pair's p-value and interval unchanged, and a seed reproduces them in every version. Bounded integers use Lemire's unbiased method.

Defaults: `--test randomization`, `--correction holm`, `--seed 0`, `--trials 10000`, `--bootstrap 10000`, `--confidence 0.95`, `--alpha 0.05`, `--min-queries 20`.

## Missing queries and small samples

Without `-c`, a query that one run lacks is dropped from that pair's sample and reported (`comparison-queries-differ`). `-c` scores it 0 instead. A comparison with fewer than `--min-queries` (default 20) pairs is reported as `small-sample`.

## Implementation note

The random-number generator and the statistical functions are implemented in this crate. Each is a few dozen lines, and owning them pins seeded results to a documented algorithm independent of other crates' release choices. See [docs/metrics-and-parity.md](metrics-and-parity.md#parity) for the full SciPy, NumPy, and statsmodels parity suite (`tests/stats_parity.rs`).
