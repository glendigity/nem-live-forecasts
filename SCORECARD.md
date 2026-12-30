## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5894` (`v3`: 825 · `v4`: 1516 · `v5`: 3553)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,345,628.67` vs AEMO Baseline `A$1,950,249.14` (**+395,379.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,301,609.72` vs AEMO Baseline `A$1,909,056.79` (**+392,552.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,632.94` vs AEMO Baseline `A$67,245.46` (**-8,612.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,390,101.53` (`803.6 MWh`) vs AEMO Baseline `A$1,996,077.06` (`726.3 MWh`) (**+394,024.47**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.14 | 9.33 | -23.1% |
| QLD1 | 10.97 | 8.14 | -25.8% |
| SA1 | 27.06 | 21.89 | -19.1% |
| TAS1 | 19.97 | 13.70 | -31.4% |
| VIC1 | 23.38 | 16.80 | -28.2% |
