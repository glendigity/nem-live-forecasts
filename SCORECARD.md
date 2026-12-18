## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2660` (`v3`: 825 · `v4`: 1516 · `v5`: 319)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,239,182.32` vs AEMO Baseline `A$1,001,076.16` (**+238,106.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,219,617.92` vs AEMO Baseline `A$981,375.66` (**+238,242.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,407.09` vs AEMO Baseline `A$36,326.42` (**-4,919.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,214,478.43` (`100.1 MWh`) vs AEMO Baseline `A$998,764.47` (`301.0 MWh`) (**+215,713.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.31 | 11.36 | -30.3% |
| QLD1 | 14.36 | 10.48 | -27.0% |
| SA1 | 40.66 | 34.15 | -16.0% |
| TAS1 | 15.41 | 12.01 | -22.0% |
| VIC1 | 15.51 | 12.52 | -19.2% |
