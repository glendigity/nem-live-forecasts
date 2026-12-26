## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4711` (`v3`: 825 · `v4`: 1516 · `v5`: 2370)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,933,374.52` vs AEMO Baseline `A$1,612,054.45` (**+321,320.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,899,432.20` vs AEMO Baseline `A$1,579,320.62` (**+320,111.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,403.39` vs AEMO Baseline `A$54,535.87` (**-6,132.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,947,835.59` (`494.9 MWh`) vs AEMO Baseline `A$1,633,856.49` (`427.8 MWh`) (**+313,979.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.89 | 9.64 | -25.2% |
| QLD1 | 10.90 | 8.13 | -25.4% |
| SA1 | 29.57 | 24.55 | -17.0% |
| TAS1 | 19.43 | 13.58 | -30.1% |
| VIC1 | 23.89 | 17.14 | -28.3% |
