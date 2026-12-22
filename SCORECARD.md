## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3652` (`v3`: 825 · `v4`: 1516 · `v5`: 1311)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,566,930.81` vs AEMO Baseline `A$1,313,929.19` (**+253,001.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,540,162.06` vs AEMO Baseline `A$1,287,105.99` (**+253,056.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$40,137.78` vs AEMO Baseline `A$46,091.51` (**-5,953.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,559,137.60` (`527.0 MWh`) vs AEMO Baseline `A$1,304,701.07` (`426.9 MWh`) (**+254,436.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.18 | 10.24 | -27.8% |
| QLD1 | 12.12 | 8.99 | -25.9% |
| SA1 | 34.96 | 28.78 | -17.7% |
| TAS1 | 16.79 | 12.90 | -23.2% |
| VIC1 | 19.45 | 14.15 | -27.2% |
