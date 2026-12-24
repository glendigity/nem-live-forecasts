## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4260` (`v3`: 825 · `v4`: 1516 · `v5`: 1919)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,875,407.47` vs AEMO Baseline `A$1,576,720.52` (**+298,686.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,843,529.20` vs AEMO Baseline `A$1,545,712.19` (**+297,817.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,233.90` vs AEMO Baseline `A$52,387.62` (**-6,153.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,892,929.32` (`793.0 MWh`) vs AEMO Baseline `A$1,591,531.54` (`642.9 MWh`) (**+301,397.78**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.42 | 9.91 | -26.2% |
| QLD1 | 11.55 | 8.58 | -25.7% |
| SA1 | 32.13 | 26.61 | -17.2% |
| TAS1 | 19.45 | 13.81 | -29.0% |
| VIC1 | 25.16 | 18.07 | -28.2% |
