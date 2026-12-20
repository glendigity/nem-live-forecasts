## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3306` (`v3`: 825 · `v4`: 1516 · `v5`: 965)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,856.18` vs AEMO Baseline `A$1,132,067.76` (**+253,788.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,203.92` vs AEMO Baseline `A$1,108,574.16` (**+253,629.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,037.18` vs AEMO Baseline `A$42,838.18` (**-5,800.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,392,736.97` (`187.1 MWh`) vs AEMO Baseline `A$1,144,996.27` (`164.8 MWh`) (**+247,740.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.72 | 10.51 | -28.6% |
| QLD1 | 12.66 | 9.43 | -25.5% |
| SA1 | 34.49 | 28.99 | -16.0% |
| TAS1 | 14.89 | 11.61 | -22.0% |
| VIC1 | 15.80 | 12.16 | -23.0% |
