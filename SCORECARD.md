## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3200` (`v3`: 825 · `v4`: 1516 · `v5`: 859)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,357,228.44` vs AEMO Baseline `A$1,103,773.64` (**+253,454.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,334,156.60` vs AEMO Baseline `A$1,080,706.09` (**+253,450.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,269.23` vs AEMO Baseline `A$41,871.42` (**-5,602.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,387.78` (`482.3 MWh`) vs AEMO Baseline `A$1,130,022.05` (`593.5 MWh`) (**+237,365.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.98 | 10.69 | -28.6% |
| QLD1 | 12.88 | 9.58 | -25.7% |
| SA1 | 35.36 | 29.75 | -15.9% |
| TAS1 | 15.13 | 11.80 | -22.0% |
| VIC1 | 16.12 | 12.42 | -23.0% |
