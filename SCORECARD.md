## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2802` (`v3`: 825 · `v4`: 1516 · `v5`: 461)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,265,109.79` vs AEMO Baseline `A$1,042,067.06` (**+223,042.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,244,907.67` vs AEMO Baseline `A$1,021,565.27` (**+223,342.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,280.77` vs AEMO Baseline `A$37,190.50` (**-4,909.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,267,155.74` (`344.8 MWh`) vs AEMO Baseline `A$1,048,485.39` (`351.6 MWh`) (**+218,670.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.01 | 11.24 | -29.8% |
| QLD1 | 13.90 | 10.20 | -26.7% |
| SA1 | 39.11 | 32.96 | -15.7% |
| TAS1 | 15.07 | 11.96 | -20.6% |
| VIC1 | 15.43 | 12.63 | -18.2% |
