## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3417` (`v3`: 825 · `v4`: 1516 · `v5`: 1076)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,373,589.86` vs AEMO Baseline `A$1,092,489.59` (**+281,100.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,348,794.47` vs AEMO Baseline `A$1,067,916.00` (**+280,878.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,514.01` vs AEMO Baseline `A$44,458.07` (**-5,944.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,426,566.71` (`794.6 MWh`) vs AEMO Baseline `A$1,151,210.31` (`793.4 MWh`) (**+275,356.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.65 | 10.60 | -27.6% |
| QLD1 | 12.71 | 9.37 | -26.3% |
| SA1 | 34.68 | 28.61 | -17.5% |
| TAS1 | 15.08 | 11.65 | -22.7% |
| VIC1 | 16.01 | 12.37 | -22.8% |
