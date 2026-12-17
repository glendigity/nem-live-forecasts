## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2457` (`v3`: 825 · `v4`: 1516 · `v5`: 116)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,912.30` vs AEMO Baseline `A$953,123.61` (**+225,788.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,865.17` vs AEMO Baseline `A$934,770.03` (**+226,095.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,913.35` vs AEMO Baseline `A$34,771.87` (**-4,858.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,174,833.58` (`77.1 MWh`) vs AEMO Baseline `A$958,588.79` (`189.6 MWh`) (**+216,244.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.52 | 11.31 | -31.6% |
| QLD1 | 14.42 | 10.58 | -26.6% |
| SA1 | 43.26 | 36.37 | -15.9% |
| TAS1 | 15.66 | 12.08 | -22.9% |
| VIC1 | 15.91 | 12.78 | -19.7% |
