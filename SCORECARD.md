## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4106` (`v3`: 825 · `v4`: 1516 · `v5`: 1765)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,859,613.53` vs AEMO Baseline `A$1,559,992.95` (**+299,620.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,828,938.05` vs AEMO Baseline `A$1,529,694.34` (**+299,243.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,295.25` vs AEMO Baseline `A$51,413.27` (**-6,118.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,856,080.17` (`369.3 MWh`) vs AEMO Baseline `A$1,566,639.29` (`321.4 MWh`) (**+289,440.88**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.46 | 9.89 | -26.5% |
| QLD1 | 11.57 | 8.62 | -25.5% |
| SA1 | 32.85 | 27.14 | -17.4% |
| TAS1 | 19.51 | 13.79 | -29.3% |
| VIC1 | 25.57 | 18.32 | -28.3% |
