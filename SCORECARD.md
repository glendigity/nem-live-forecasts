## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3347` (`v3`: 825 · `v4`: 1516 · `v5`: 1006)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,820.31` vs AEMO Baseline `A$1,132,801.81` (**+253,018.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,361,878.89` vs AEMO Baseline `A$1,109,047.79` (**+252,831.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,272.12` vs AEMO Baseline `A$43,077.00` (**-5,804.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,397,466.50` (`408.6 MWh`) vs AEMO Baseline `A$1,147,519.26` (`250.2 MWh`) (**+249,947.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.83 | 10.66 | -28.1% |
| QLD1 | 12.70 | 9.40 | -26.0% |
| SA1 | 34.31 | 28.81 | -16.0% |
| TAS1 | 14.80 | 11.53 | -22.1% |
| VIC1 | 15.71 | 12.07 | -23.2% |
