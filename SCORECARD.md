## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4420` (`v3`: 825 · `v4`: 1516 · `v5`: 2079)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,898,279.81` vs AEMO Baseline `A$1,587,861.45` (**+310,418.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,865,616.74` vs AEMO Baseline `A$1,556,162.43` (**+309,454.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,879.49` vs AEMO Baseline `A$53,004.54` (**-6,125.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,912,817.23` (`463.1 MWh`) vs AEMO Baseline `A$1,609,083.62` (`376.7 MWh`) (**+303,733.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.18 | 9.78 | -25.8% |
| QLD1 | 11.34 | 8.43 | -25.6% |
| SA1 | 31.19 | 25.84 | -17.1% |
| TAS1 | 19.20 | 13.69 | -28.7% |
| VIC1 | 24.75 | 17.78 | -28.2% |
