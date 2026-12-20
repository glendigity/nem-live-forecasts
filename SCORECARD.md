## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3196` (`v3`: 825 · `v4`: 1516 · `v5`: 855)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,357,228.44` vs AEMO Baseline `A$1,103,773.64` (**+253,454.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,334,156.60` vs AEMO Baseline `A$1,080,706.09` (**+253,450.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,244.77` vs AEMO Baseline `A$41,845.30` (**-5,600.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,368,299.91` (`482.3 MWh`) vs AEMO Baseline `A$1,130,027.40` (`593.5 MWh`) (**+238,272.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.99 | 10.70 | -28.6% |
| QLD1 | 12.89 | 9.59 | -25.7% |
| SA1 | 35.39 | 29.77 | -15.9% |
| TAS1 | 15.15 | 11.82 | -22.0% |
| VIC1 | 16.14 | 12.43 | -23.0% |
