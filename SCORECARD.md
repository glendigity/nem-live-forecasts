## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4065` (`v3`: 825 · `v4`: 1516 · `v5`: 1724)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,847,103.79` vs AEMO Baseline `A$1,546,036.47` (**+301,067.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,816,639.78` vs AEMO Baseline `A$1,515,912.86` (**+300,726.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,117.88` vs AEMO Baseline `A$51,224.49` (**-6,106.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,855,435.50` (`565.2 MWh`) vs AEMO Baseline `A$1,565,497.97` (`494.5 MWh`) (**+289,937.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.55 | 9.96 | -26.5% |
| QLD1 | 11.64 | 8.67 | -25.5% |
| SA1 | 33.14 | 27.37 | -17.4% |
| TAS1 | 19.29 | 13.76 | -28.7% |
| VIC1 | 25.81 | 18.50 | -28.3% |
