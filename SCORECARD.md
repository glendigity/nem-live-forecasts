## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3732` (`v3`: 825 · `v4`: 1516 · `v5`: 1391)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,810,027.07` vs AEMO Baseline `A$1,512,147.78` (**+297,879.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,781,471.17` vs AEMO Baseline `A$1,483,791.96` (**+297,679.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,793.20` vs AEMO Baseline `A$48,808.00` (**-6,014.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,798,413.45` (`264.2 MWh`) vs AEMO Baseline `A$1,518,098.45` (`368.4 MWh`) (**+280,315.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.02 | 10.16 | -27.5% |
| QLD1 | 12.00 | 8.91 | -25.8% |
| SA1 | 35.52 | 29.25 | -17.7% |
| TAS1 | 18.05 | 14.10 | -21.9% |
| VIC1 | 27.66 | 19.66 | -28.9% |
