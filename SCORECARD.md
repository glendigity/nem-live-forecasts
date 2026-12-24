## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4426` (`v3`: 825 · `v4`: 1516 · `v5`: 2085)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,900,195.89` vs AEMO Baseline `A$1,588,663.36` (**+311,532.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,867,491.15` vs AEMO Baseline `A$1,556,947.68` (**+310,543.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,921.43` vs AEMO Baseline `A$53,046.63` (**-6,125.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,915,126.00` (`501.5 MWh`) vs AEMO Baseline `A$1,610,016.27` (`392.1 MWh`) (**+305,109.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.17 | 9.78 | -25.7% |
| QLD1 | 11.32 | 8.42 | -25.6% |
| SA1 | 31.15 | 25.81 | -17.1% |
| TAS1 | 19.26 | 13.73 | -28.7% |
| VIC1 | 24.80 | 17.81 | -28.2% |
