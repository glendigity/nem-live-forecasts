## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4266` (`v3`: 825 · `v4`: 1516 · `v5`: 1925)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,876,496.19` vs AEMO Baseline `A$1,576,695.82` (**+299,800.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,844,599.79` vs AEMO Baseline `A$1,545,663.47` (**+298,936.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,255.67` vs AEMO Baseline `A$52,409.36` (**-6,153.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,894,531.80` (`776.3 MWh`) vs AEMO Baseline `A$1,593,834.37` (`665.1 MWh`) (**+300,697.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.41 | 9.90 | -26.2% |
| QLD1 | 11.55 | 8.58 | -25.7% |
| SA1 | 32.09 | 26.57 | -17.2% |
| TAS1 | 19.42 | 13.79 | -29.0% |
| VIC1 | 25.13 | 18.05 | -28.1% |
