## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4215` (`v3`: 825 · `v4`: 1516 · `v5`: 1874)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,866,100.63` vs AEMO Baseline `A$1,573,334.84` (**+292,765.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,834,584.39` vs AEMO Baseline `A$1,542,610.81` (**+291,973.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,000.84` vs AEMO Baseline `A$52,142.59` (**-6,141.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,889,471.66` (`710.0 MWh`) vs AEMO Baseline `A$1,583,705.75` (`411.8 MWh`) (**+305,765.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.48 | 9.95 | -26.2% |
| QLD1 | 11.57 | 8.61 | -25.6% |
| SA1 | 32.42 | 26.84 | -17.2% |
| TAS1 | 19.41 | 13.71 | -29.3% |
| VIC1 | 25.20 | 18.10 | -28.2% |
