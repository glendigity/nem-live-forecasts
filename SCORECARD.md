## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4630` (`v3`: 825 · `v4`: 1516 · `v5`: 2289)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,916,729.64` vs AEMO Baseline `A$1,600,834.67` (**+315,894.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,883,375.88` vs AEMO Baseline `A$1,568,550.85` (**+314,825.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,125.20` vs AEMO Baseline `A$54,254.80` (**-6,129.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,939,156.39` (`732.0 MWh`) vs AEMO Baseline `A$1,631,528.22` (`681.8 MWh`) (**+307,628.17**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.99 | 9.70 | -25.3% |
| QLD1 | 11.01 | 8.21 | -25.4% |
| SA1 | 30.00 | 24.91 | -17.0% |
| TAS1 | 19.27 | 13.61 | -29.4% |
| VIC1 | 24.22 | 17.35 | -28.4% |
