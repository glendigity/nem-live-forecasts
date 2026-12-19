## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2983` (`v3`: 825 · `v4`: 1516 · `v5`: 642)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,301,645.01` vs AEMO Baseline `A$1,060,383.38` (**+241,261.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,280,263.45` vs AEMO Baseline `A$1,038,876.66` (**+241,386.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,273.42` vs AEMO Baseline `A$38,406.53` (**-5,133.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,287,622.15` (`169.7 MWh`) vs AEMO Baseline `A$1,076,659.34` (`492.2 MWh`) (**+210,962.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.47 | 10.95 | -29.3% |
| QLD1 | 13.36 | 9.88 | -26.1% |
| SA1 | 37.17 | 31.35 | -15.7% |
| TAS1 | 14.68 | 11.67 | -20.5% |
| VIC1 | 15.18 | 12.36 | -18.5% |
