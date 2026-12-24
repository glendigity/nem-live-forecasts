## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4329` (`v3`: 825 · `v4`: 1516 · `v5`: 1988)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,886,389.69` vs AEMO Baseline `A$1,579,680.90` (**+306,708.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,854,268.28` vs AEMO Baseline `A$1,548,590.21` (**+305,678.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,459.49` vs AEMO Baseline `A$52,610.42` (**-6,150.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,895,826.54` (`532.2 MWh`) vs AEMO Baseline `A$1,595,395.72` (`601.8 MWh`) (**+300,430.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.28 | 9.81 | -26.1% |
| QLD1 | 11.46 | 8.51 | -25.8% |
| SA1 | 31.71 | 26.26 | -17.2% |
| TAS1 | 19.26 | 13.71 | -28.8% |
| VIC1 | 24.87 | 17.89 | -28.1% |
