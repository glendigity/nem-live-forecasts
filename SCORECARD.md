## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4192` (`v3`: 825 · `v4`: 1516 · `v5`: 1851)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,856,162.92` vs AEMO Baseline `A$1,562,868.88` (**+293,294.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,824,846.69` vs AEMO Baseline `A$1,532,377.36` (**+292,469.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,833.89` vs AEMO Baseline `A$51,972.18` (**-6,138.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,878,365.33` (`626.0 MWh`) vs AEMO Baseline `A$1,578,708.72` (`279.3 MWh`) (**+299,656.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.52 | 9.96 | -26.3% |
| QLD1 | 11.58 | 8.62 | -25.6% |
| SA1 | 32.58 | 26.96 | -17.2% |
| TAS1 | 19.41 | 13.69 | -29.5% |
| VIC1 | 25.22 | 18.09 | -28.3% |
