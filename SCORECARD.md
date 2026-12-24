## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4369` (`v3`: 825 · `v4`: 1516 · `v5`: 2028)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,887,610.56` vs AEMO Baseline `A$1,580,470.68` (**+307,139.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,855,355.82` vs AEMO Baseline `A$1,549,263.33` (**+306,092.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,598.93` vs AEMO Baseline `A$52,750.20` (**-6,151.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,895,158.84` (`421.0 MWh`) vs AEMO Baseline `A$1,595,431.02` (`508.7 MWh`) (**+299,727.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.21 | 9.76 | -26.1% |
| QLD1 | 11.40 | 8.47 | -25.7% |
| SA1 | 31.48 | 26.07 | -17.2% |
| TAS1 | 19.19 | 13.66 | -28.8% |
| VIC1 | 24.74 | 17.80 | -28.0% |
