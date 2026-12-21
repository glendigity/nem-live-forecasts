## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3330` (`v3`: 825 · `v4`: 1516 · `v5`: 989)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,792.25` vs AEMO Baseline `A$1,132,404.70` (**+253,387.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,017.49` vs AEMO Baseline `A$1,108,796.92` (**+253,220.57**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,128.73` vs AEMO Baseline `A$42,938.89` (**-5,810.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,398,332.75` (`271.6 MWh`) vs AEMO Baseline `A$1,150,548.92` (`191.4 MWh`) (**+247,783.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.80 | 10.62 | -28.2% |
| QLD1 | 12.65 | 9.39 | -25.8% |
| SA1 | 34.35 | 28.88 | -15.9% |
| TAS1 | 14.83 | 11.56 | -22.0% |
| VIC1 | 15.73 | 12.10 | -23.1% |
