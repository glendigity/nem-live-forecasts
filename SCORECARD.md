## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3545` (`v3`: 825 · `v4`: 1516 · `v5`: 1204)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,509,772.39` vs AEMO Baseline `A$1,257,172.85` (**+252,599.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,484,134.06` vs AEMO Baseline `A$1,231,602.56` (**+252,531.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,801.38` vs AEMO Baseline `A$44,801.07` (**-5,999.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,512,244.80` (`248.1 MWh`) vs AEMO Baseline `A$1,262,347.44` (`197.3 MWh`) (**+249,897.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.43 | 10.36 | -28.2% |
| QLD1 | 12.36 | 9.14 | -26.0% |
| SA1 | 33.95 | 27.97 | -17.6% |
| TAS1 | 16.25 | 12.47 | -23.2% |
| VIC1 | 17.72 | 13.07 | -26.2% |
