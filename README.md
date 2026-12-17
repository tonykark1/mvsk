# MVSK out-of-sample portfolio optimization: v17 solver audit

> **Superseded.** This audit led to the corrected v18 study and the v19 follow-up, now at **[tonykark1/mvsk-vs-mean-variance-oos](https://github.com/tonykark1/mvsk-vs-mean-variance-oos)**. This repository is archived and kept for the record.

This repository documents a numerical audit of a completed out-of-sample backtest (v17) that compares mean-variance-skewness-kurtosis (MVSK) portfolio optimization with mean-variance (MV) and related controls on S&P 500 stocks. The audit found that the multistart safeguard of the nonconvex MVSK optimizer was much weaker than intended. The v17 strategy results are therefore not reported here and should not be cited as evidence for or against MVSK.

The repository contains the audit write-up and its outputs only. The backtest code, the data cache and the v17 checkpoints are not included, so the numbers below can be checked against the committed CSV but cannot be regenerated from this repository.

## Main finding

The v17 protocol solved each MVSK problem with SOLNP from eight starts: one deterministic start and seven random starts. In every one of the 20 audited episodes, only the deterministic start converged (`convergence == 0`). All seven random starts failed to converge. The random starts were sparse and boundary-heavy, with a median of 39 weights at exactly zero, 2 weights at the 15% cap and an effective number of holdings of 8.26. In practice the procedure was a single-start optimizer.

The audit reconstructed the saved objective for 20 stratified episodes exactly (maximum utility error 0) and re-solved each with 20 strictly interior feasible starts, of which only converged solutions could be selected. All 20 interior starts converged in every episode. The interior starts found a better optimum, or materially different weights, in 5 of the 20 episodes:

| Episode | Design | Date | N | v17 utility | Repaired utility | Gain | Gain / \|utility\| | L1 weight change | Status |
|---|---|---|---|---|---|---|---|---|---|
| 8 | 5y/12m | 2019-01-04 | 20 | 0.03032 | 0.03050 | 1.84e-4 | 0.61% | 0.45 | severe |
| 10 | 5y/12m | 2022-01-04 | 50 | -0.02231 | -0.01942 | 2.89e-3 | 12.95% | 0.48 | severe |
| 11 | 5y/12m | 2015-01-02 | 100 | 0.13589 | 0.13677 | 8.74e-4 | 0.64% | 0.64 | severe |
| 14 | 5y/6m | 2024-01-08 | 20 | -0.11214 | -0.11207 | 6.41e-5 | 0.06% | 0.002 | material gain, same weights |
| 16 | 5y/6m | 2020-01-06 | 50 | 0.06325 | 0.06327 | 2.65e-5 | 0.04% | 0.39 | different weights, gain below threshold |

A gain is material when it exceeds max(1e-5, 0.0005 × |v17 utility|) and severe when it exceeds ten times that threshold. The validator flags materially different weights in episodes 8, 10, 11 and 16. In each of them the largest single-weight change is about 0.15, a full position at the cap. In total, 4 of 20 episodes had a material objective improvement, 3 of 20 a severe one, and 4 of 20 materially different weights. All three severe cases are in the 5y/12m design. The median utility gain across the 20 episodes is about 1e-8, so in most episodes the v17 single start did find the optimum.

Two controls did not flag an implementation problem. A convex MV problem solved with `quadprog` solved successfully in 20 of 20 episodes and improved on the saved MV solution by at most 1.6e-6 in utility, and a local perturbation search around each repaired optimum found no further improvement (best change -2.5e-7).

The verdict is a fail for the v17 multistart protocol. This does not show that the economic conclusion reverses. It shows that v17 cannot be treated as a definitive test because the numerical search was weaker than intended.

## Research question

The project asks how robust any apparent benefit of higher-moment portfolio optimization is to universe selection, estimator instability, transaction costs, the out-of-sample design and numerical optimization. It is a stress test of an existing method, not a new optimizer.

## v17 experiment design

The figures in this section describe the v17 run as specified. They come from the run's own logs and are not reproduced by any file in this repository.

The run used three train/hold designs (3y/3m, 5y/6m and 5y/12m) and portfolio sizes N = 20, 50 and 100, with 100 persistent random universe tracks per N. Portfolios were long-only and fully invested, with a 15% single-name cap. The locked `MVSK_EMP_XI2` higher-moment specification was compared with MV and related controls, with realized turnover and cost accounting, 19 placebo perturbations, 5,000 bootstrap draws for inference, a serial-versus-parallel SOLNP reproducibility check and U-convergence diagnostics at several prefixes of the 100 universe tracks.

Historical S&P 500 membership was reconstructed from exact effective dates and cached Yahoo Finance price histories. Preprocessing requested about 735 historical tickers, of which 595 survived, giving about 2,458,000 return rows, 20,940 membership snapshots and 46 cutoff dates. This is a free-data approximation, not CRSP-quality data. Tickers are not permanent security identifiers, some historical securities are missing from Yahoo, there is no CRSP-style delisting return, historical sector and market-cap data are incomplete, ADV60 is used as a liquidity and size proxy, and data availability can leave residual survivorship bias.

## Corrective protocol

The audit implies the following changes before any full rerun: dense, strictly interior feasible starts in place of the boundary-heavy random starts; only `convergence == 0` solutions eligible for selection; per-start convergence and feasibility diagnostics saved with each fit; validation on a small pilot before a full U = 100 run. The economic and statistical specification should stay fixed so that any change in results can be attributed to the numerical correction. The corrected run (v18) is not part of this repository.

## Files

```text
docs/SOLVER_VALIDATION.md                               audit method and interpretation
results/solver_quick_validation/SUMMARY.txt             audit summary as written by the validator
results/solver_quick_validation/episode_solver_validation.csv   one row per audited episode
```

The CSV has one row per episode with the v17 and repaired utilities, the material and severe thresholds, weight differences, a projected-gradient residual, the local perturbation result, feasibility checks (weights sum to one within 1e-10, all weights in [0, 0.15]) and a status column (`PASS`, `WARN` or `FAIL_MATERIAL_BETTER_BASIN`).

## License

MIT. See [LICENSE](LICENSE).
