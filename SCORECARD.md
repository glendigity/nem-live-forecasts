## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6035` (`v3`: 825 · `v4`: 1516 · `v5`: 3694)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,404,610.22` vs AEMO Baseline `A$2,009,061.65` (**+395,548.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,359,680.94` vs AEMO Baseline `A$1,967,095.10` (**+392,585.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,879.66` vs AEMO Baseline `A$69,689.23` (**-8,809.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,427,896.62` (`335.6 MWh`) vs AEMO Baseline `A$2,029,156.37` (`103.9 MWh`) (**+398,740.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.24 | -23.2% |
| QLD1 | 10.95 | 8.13 | -25.7% |
| SA1 | 26.74 | 21.64 | -19.1% |
| TAS1 | 19.76 | 13.58 | -31.2% |
| VIC1 | 23.08 | 16.58 | -28.2% |
