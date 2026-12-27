## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5159` (`v3`: 825 · `v4`: 1516 · `v5`: 2818)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,093,132.54` vs AEMO Baseline `A$1,720,442.68` (**+372,689.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,055,383.50` vs AEMO Baseline `A$1,684,712.84` (**+370,670.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,951.09` vs AEMO Baseline `A$57,670.93` (**-6,719.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,085,027.75` (`316.9 MWh`) vs AEMO Baseline `A$1,746,083.86` (`521.6 MWh`) (**+338,943.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.50 | 9.42 | -24.7% |
| QLD1 | 10.59 | 7.95 | -24.9% |
| SA1 | 27.80 | 23.06 | -17.0% |
| TAS1 | 18.93 | 13.14 | -30.6% |
| VIC1 | 22.51 | 16.24 | -27.8% |
