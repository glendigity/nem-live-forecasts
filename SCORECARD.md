## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3435` (`v3`: 825 · `v4`: 1516 · `v5`: 1094)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,467,716.57` vs AEMO Baseline `A$1,224,140.96` (**+243,575.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,442,691.60` vs AEMO Baseline `A$1,199,277.15` (**+243,414.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,588.20` vs AEMO Baseline `A$44,533.92` (**-5,945.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,478,664.89` (`545.6 MWh`) vs AEMO Baseline `A$1,226,514.12` (`478.6 MWh`) (**+252,150.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.63 | 10.58 | -27.7% |
| QLD1 | 12.66 | 9.34 | -26.2% |
| SA1 | 34.68 | 28.63 | -17.4% |
| TAS1 | 16.48 | 12.63 | -23.3% |
| VIC1 | 17.64 | 13.10 | -25.7% |
