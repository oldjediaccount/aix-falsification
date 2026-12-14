# Falsification ledger (2026-12-14)

| # | Claim | Falsification | Corrected value | Instrument change adopted |
|---|---|---|---|---|
| 1 | Stability pair reproducible at 0.83 | Run-2 re-scoring exposed a denominator defect | true run values 0.667/0.333/0.5/0.5 across runs 2-5 (mean 0.444, sd 9.6pp) | score-from-per-receipt rule; printed-vs-receipted arithmetic reconciled |
| 2 | Zero-correctness calibration achievable | Receipts reproduced as transport artifacts (empty-response swallowing) | not a calibration result | fail-closed empty handling; observation classes (transport/empty/invalid/no-conf/incorrect/correct) |
| 3 | Geometric post-repair converts near-misses | 20/20 targeted re-asks converted 0 | honest null | root cause re-diagnosed: semantic cell assignment, not geometry |
| 4 | Protocol shape is the ARC residual gap | Oracle-audited isolation instrument shows v6 was oracle-assisted and still 0/20 | gap NOT causally isolated | solver/evaluator isolation spec (typed oracles, frozen predictions) |
| 5 | Verbalised confidence as calibrated probability | Saturation at 99-100 regardless of correctness on 2 of 3 lanes | answer-dependent propensity only | answer-independent instrument spec (logprob-based, pending transport) |
| 6 | G08 metric naming stability | root_brier10_pct was misnamed (unbinned by construction) | root_brier_unbinned_pct | review-driven rename; numbers unchanged |
