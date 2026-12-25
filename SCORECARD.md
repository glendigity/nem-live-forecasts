## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4618` (`v3`: 825 · `v4`: 1516 · `v5`: 2277)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,912,863.22` vs AEMO Baseline `A$1,601,167.84` (**+311,695.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,879,567.79` vs AEMO Baseline `A$1,568,917.35` (**+310,650.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,085.88` vs AEMO Baseline `A$54,215.47` (**-6,129.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,940,115.25` (`795.2 MWh`) vs AEMO Baseline `A$1,631,885.73` (`718.0 MWh`) (**+308,229.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.01 | 9.71 | -25.3% |
| QLD1 | 11.02 | 8.22 | -25.4% |
| SA1 | 30.07 | 24.96 | -17.0% |
| TAS1 | 19.24 | 13.63 | -29.1% |
| VIC1 | 24.29 | 17.39 | -28.4% |
