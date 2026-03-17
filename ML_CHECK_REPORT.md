# ML-Check Report: hepsim_gsoc2026_evaluation.ipynb

## Severity Table

| Finding | Severity | Status |
|---------|----------|--------|
| Verification cell used `np.random.choice` without seed | Critical | Fixed: now uses `rng.choice` with RANDOM_SEED |
| No global random seed for reproducibility | Warning | Fixed: added `np.random.seed(RANDOM_SEED)` and `RANDOM_SEED = 42` |
| Inconsistent seed usage (42 vs RANDOM_SEED) | Info | Fixed: all use RANDOM_SEED |
| Train/test split before feature computation | OK | Features computed from raw X, then split. No leakage. |
| Target in features | OK | Labels not used in feature computation |
| NaN/Inf handling | OK | `valid = np.isfinite(features_rf).all(axis=1)` filters bad rows |
| Test set used once | OK | Single train/test split, test only for final eval |

## Code Fixes Applied

1. **Cell 2**: Added `RANDOM_SEED = 42` and `np.random.seed(RANDOM_SEED)` at top.
2. **Cell 17**: Replaced `np.random.choice(..., replace=False)` with `rng = np.random.default_rng(RANDOM_SEED)` and `rng.choice(...)`.
3. **Cells 22, 23, 27**: Replaced hardcoded `random_state=42` with `RANDOM_SEED`.

## Reproducibility Score: 4/5

**Recommendations:**
- All random operations now use RANDOM_SEED. Changing it at the top reproduces full run.
- For stricter repro: consider `sklearn.utils.check_random_state(RANDOM_SEED)` and passing it to all sklearn calls.
- Data download from Zenodo is deterministic (same files). EnergyFlow (if used) may have its own caching.
