## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3808` (`v3`: 825 · `v4`: 1516 · `v5`: 1467)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,672.13` vs AEMO Baseline `A$1,540,305.96` (**+294,366.17**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,829.75` vs AEMO Baseline `A$1,511,551.40` (**+294,278.36**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,943.92` vs AEMO Baseline `A$50,016.31` (**-6,072.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,813,552.45` (`20.4 MWh`) vs AEMO Baseline `A$1,530,687.20` (`86.4 MWh`) (**+282,865.25**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.85 | 10.05 | -27.4% |
| QLD1 | 11.89 | 8.82 | -25.8% |
| SA1 | 35.01 | 28.84 | -17.6% |
| TAS1 | 17.78 | 13.94 | -21.6% |
| VIC1 | 27.21 | 19.37 | -28.8% |
