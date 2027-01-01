## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6340` (`v3`: 825 · `v4`: 1516 · `v5`: 3999)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,534,881.36` vs AEMO Baseline `A$2,092,958.06` (**+441,923.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,487,488.76` vs AEMO Baseline `A$2,048,816.00` (**+438,672.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,229.39` vs AEMO Baseline `A$72,108.90` (**-8,879.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,550,718.15` (`580.4 MWh`) vs AEMO Baseline `A$2,120,924.91` (`559.6 MWh`) (**+429,793.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.79 | 9.12 | -22.7% |
| QLD1 | 10.81 | 8.04 | -25.6% |
| SA1 | 26.53 | 21.45 | -19.2% |
| TAS1 | 19.32 | 13.50 | -30.1% |
| VIC1 | 22.36 | 16.07 | -28.1% |
