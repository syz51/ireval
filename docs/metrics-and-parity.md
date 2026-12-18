# Metrics, evaluation semantics, and parity

## Inputs

| Kind | TREC format | JSON Lines |
| --- | --- | --- |
| Qrels | `qid iter docid rel` | `{"qid": "q1", "docid": "d7", "rel": 2}` |
| Run | `qid Q0 docid rank score tag` | `{"qid": "q1", "docid": "d7", "score": 12.5}` (optional `"tag"`) |

- The format is detected from the first record (`{` means JSON Lines). `--qrels-format` and `--run-format` override the detection.
- TREC fields are separated by whitespace. Blank lines and lines starting with `#` are skipped, and a leading UTF-8 byte order mark is ignored.
- In JSON, `qid` and `docid` may be strings or integers, and unknown fields are ignored.
- The `iter`, `Q0` and `rank` columns are ignored, as in `trec_eval`: ranks always come from the scores. An integer rank, and an integer `rank` field in JSON, is read only to report tied scores that the ranking reorders (`tie-reorders-run`).
- `rel` must be an integer. A score that is not a number, or is NaN, is an error.
- A repeated `(qid, docid)` in the qrels is an error. Errors name the file and line.

## Evaluation semantics

**Ranking.** Each query's documents are sorted by score descending, with ties broken by docid descending in byte order. This is `trec_eval`'s `comp_sim_docno` in `form_res_rels.c`; the parity fixtures contain 228 ranked lists with tied scores. The written rank order of tied documents is not kept: a run that needs its order must give strictly decreasing scores, such as `score = N + 1 - rank`. When the tie-break changes the written order, the `tie-reorders-run` finding reports it. `-M/--max-docs N` then keeps the top N documents (`trec_eval -M`).

**Judgments.** A retrieved document is judged when the qrels hold a label of 0 or more for it. A document missing from the qrels, or carrying a negative label, is unjudged. Negative labels are `trec_eval`'s "in pool but unjudged". An unjudged document is never relevant.

**Relevance.** A document is relevant when its label is at least the relevance level: `-l/--relevance-level`, default 1, as `trec_eval -l`. R, the query's relevant count, counts judged documents at or above that level. nDCG ignores the level, as in `trec_eval`.

**Query set**, chosen with `--missing`:

| Mode | Queries averaged | Reference |
| --- | --- | --- |
| `skip` (default) | Queries present in both the qrels and the run | `trec_eval` default |
| `zero` (`-c`) | Every qrels query. A query absent from the run is evaluated as an empty ranking: 0 on every metric except NumRel. | `trec_eval -c` |

In both modes, queries in a run but not in the qrels are ignored and reported. A qrels query with no relevant document is still averaged in, as `trec_eval` does, and is reported (`query-without-relevant`). A run that shares no query with the qrels is an error in both modes (exit 2), as in `trec_eval` 9.0.8, which stops with "No queries with both results and relevance info" even under `-c`.

**Duplicates.** A document listed twice for one query makes `trec_eval` abort, and `ireval` refuses the run the same way (exit 2, naming both lines). `--duplicates first` keeps the higher-ranked copy and reports a `run-duplicate-doc` finding. Like `trec_eval`, which checks only the queries it evaluates, `ireval` accepts duplicates in run queries that have no judgments; they are reported as a `run-duplicate-doc` warning with `evaluated: false`.

**Aggregation.** Over the query set, metrics are averaged and the counts NumRet, NumRel, NumRelRet and NumQ are summed. Both rules are `trec_eval`'s.

## Metrics

Notation for one query: the ranking is `r_1 … r_n` after `-M`. `rel(i)` is 1 when `r_i` is relevant. `R` is the number of relevant judged documents, and `N` the number of judged non-relevant documents (labels `0 ≤ l < level`). `g(l)` is the gain of label `l`, counted only when `l > 0`. All logarithms are base 2. A metric whose denominator would be 0 scores 0.

Names are case-insensitive. Output uses the first name in each row.

| Metric | Also accepted | Definition | Reference (verified) |
| --- | --- | --- | --- |
| `P@k` | `P_k`, `P.k`, `precision@k` | `Σ_{i≤min(k,n)} rel(i) / k`: a short ranking is padded with non-relevant documents | `trec_eval` `P_k`; pytrec_eval |
| `R@k` | `recall_k`, `recall@k` | `Σ_{i≤min(k,n)} rel(i) / R` | `trec_eval` `recall_k`; pytrec_eval |
| `AP` | `map` | `Σ_i rel(i)·(Σ_{j≤i} rel(j))/i / R` | `trec_eval` `map`; pytrec_eval |
| `AP@k` | `map_cut_k`, `map@k` | As AP over `i ≤ k`, still divided by `R` (not `min(k, R)`) | `trec_eval` `map_cut_k`; pytrec_eval |
| `Rprec` | `R-prec` | `Σ_{i≤min(R,n)} rel(i) / R` | `trec_eval` `Rprec`; pytrec_eval |
| `RR` | `recip_rank`, `MRR` | `1 / (rank of the first relevant document)`, or 0 if none is retrieved | `trec_eval` `recip_rank`; pytrec_eval |
| `RR@k` | `MRR@k`, `recip_rank@k` | RR over the top k only | `trec_eval -M k -m recip_rank` |
| `nDCG` | `ndcg` | `DCG / IDCG` with `DCG = Σ_i g(l_i)/log(i+1)`, `g(l) = l`. IDCG is the DCG of all judged labels in descending order. Ignores `-l`. | `trec_eval` `ndcg`; pytrec_eval; ranx `ndcg` |
| `nDCG@k` | `ndcg_cut_k`, `ndcg@k` | DCG over the top k / IDCG over the top k ideal | `trec_eval` `ndcg_cut_k`; pytrec_eval; ranx `ndcg@k` |
| `nDCG_exp`, `nDCG_exp@k` | `nDCG(dcg='exp-log2')@k`, `ndcg_burges` | As nDCG with `g(l) = 2^l − 1` | ranx `ndcg_burges` (ir_measures `nDCG(dcg='exp-log2')`) |
| `Success@k` | `success_k` | 1 if any relevant document is in the top k | `trec_eval` `success_k`; pytrec_eval |
| `Bpref` | `bpref` | `(1/R) Σ_{relevant retrieved r} (1 − min(n_r, R)/min(N, R))`, where `n_r` counts judged non-relevant documents ranked above `r`. The term is 1 when `n_r = 0`. Unjudged documents are skipped. | `trec_eval` `bpref`; pytrec_eval |
| `Judged@k` | `judged_k` | Judged documents in the top `min(k,n)` / `min(k,n)` | ir_measures `Judged@k` (see divergences) |
| `NumRet` | `num_ret` | `n` (summed) | `trec_eval` `num_ret` |
| `NumRel` | `num_rel` | `R` (summed) | `trec_eval` `num_rel` |
| `NumRelRet` | `num_rel_ret` | `Σ_i rel(i)` (summed) | `trec_eval` `num_rel_ret` |
| `NumQ` | `num_q` | Number of queries averaged | `trec_eval` `num_q` |

`P`, `R`, `Success` and `Judged` need a cutoff. When one is written without `@k`, it expands to one metric per entry of `[ireval] cutoffs`. If no cutoffs are configured, that is an error. `AP`, `RR`, `nDCG` and `nDCG_exp` without `@k` use the whole ranking. With no `-m` and no configured metrics, `eval` prints AP, nDCG@10, P@10, R@100, RR, Bpref, NumQ, NumRet, NumRel and NumRelRet.

## Known divergences from reference tools

- **`trec_eval -c` and NumRel.** With `-c`, `trec_eval` sums `num_rel` over all qrels counting labels `> 0`, whatever `-l` is. `ireval` sums the per-query R. The two differ only with `-c` and `-l` greater than 1.
- **ir_measures `Judged@k`.** ir_measures breaks score ties by docid *ascending*. It counts a negative label as judged and divides by zero on an empty ranking. It also reports 0 for qrels queries absent from the run even without `-c`. `ireval` uses `trec_eval`'s order and judgments, and the parity tests feed ir_measures a tie-free, negative-free equivalent.
- **`trec_eval` 10 `unj@k`.** This measure is the unjudged fraction with denominator `k`: a short ranking is padded with judged documents. `Judged@k` divides by `min(k, n)`.
- **ranx.** ranx's tie order is not `trec_eval`'s. It agrees on nDCG and `ndcg_burges` once ties are removed.
- **`trec_eval` 10.0-rc3** aborts with "result qid … not found" when a qrels query is missing from the run and `-c` is not given. Version 9.0.8 skips such queries, and so does `ireval`.
- **Parsing.** `trec_eval` reads `rel` with `atol`, so `1.7` becomes 1; `ireval` rejects it. `trec_eval` checks duplicates after `-M` truncation; `ireval` checks the whole list.

## Parity

`cargo test` runs offline against committed fixtures. [`parity/`](../parity/README.md) holds the generators and the steps to rebuild the reference binaries.

**Metrics** (`tests/parity.rs`). The 100 randomized cases contain:

- 699 qrels queries and 6,542 run lines;
- 228 ranked lists with tied scores, 117 single-document lists and 2,992 unjudged retrieved documents;
- 278 negative labels, 215 queries with no relevant document, and graded labels up to 4;
- 110 qrels queries missing from runs and 88 run queries missing from qrels;
- mixed docid styles, to exercise byte-order tie-breaking;
- every tenth case in JSON Lines.

Each case is evaluated in three configurations: the default; `-c` with level 1 or 2; and a random combination of level (0–3), missing mode and `-M`.

| Metric | Reference values compared | Max \|ireval − reference\| |
| --- | --- | --- |
| P, R, Success @1,3,5,10,20,50 | `trec_eval` 9.0.8: 12,402 each; 10.0-rc3: 9,090; pytrec_eval: 9,972 | ≤ 1.2e-16 |
| AP, AP@k, nDCG, nDCG@k | `trec_eval` 9.0.8: 14,469; 10.0-rc3: 10,605; pytrec_eval: 11,634 | ≤ 1.2e-16 |
| nDCG, nDCG@k | ranx `ndcg`: 8,694 | ≤ 1.2e-16 |
| nDCG_exp, nDCG_exp@k | ranx `ndcg_burges`: 8,694 | ≤ 1.2e-16 |
| RR, RR@k | `trec_eval` 9.0.8: 14,469 (RR@k via `-M`); 10.0-rc3: 10,605; pytrec_eval: 1,662 | ≤ 5.6e-17 |
| Rprec, Bpref | `trec_eval` 9.0.8: 2,067 each; 10.0-rc3: 1,515; pytrec_eval: 1,662 | ≤ 1.2e-16 |
| Judged@k | ir_measures 0.4.3: 11,658 | ≤ 1.2e-16 |
| NumRet, NumRel, NumRelRet, NumQ | `trec_eval` 9.0.8 and 10.0-rc3 | 0 |

The largest difference, 1.1e-16, is one unit in the last place. The references differ from each other by the same amount: for nDCG, pytrec_eval and ranx sometimes produce one value and the locally built `trec_eval` another, one ulp apart. Aggregates add summation-order differences of the same size.

**Statistics** (`tests/stats_parity.rs`), against SciPy 1.18.1, NumPy 2.5.4 and statsmodels 0.15.0:

- Student t tail: 168 points, relative error ≤ 3.2e-12.
- Paired t-test: 58 samples, relative error ≤ 3.0e-11. The worst case is an n = 2 sample with nearly constant differences, where SciPy itself warns of catastrophic cancellation.
- Exact sign-flip p-values: equal to rational enumeration in all 39 cases.
- Monte Carlo p-values: 15 comparisons, and bootstrap intervals: 16 comparisons, both within Monte Carlo error.
- Quantiles, Holm and BH adjustments: exact to 1e-14.
