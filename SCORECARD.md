## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5591` (`v3`: 825 · `v4`: 1516 · `v5`: 3250)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,274,085.85` vs AEMO Baseline `A$1,887,164.20` (**+386,921.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,232,479.70` vs AEMO Baseline `A$1,848,066.97` (**+384,412.73**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$54,768.57` vs AEMO Baseline `A$62,382.86` (**-7,614.29**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,275,904.63` (`527.7 MWh`) vs AEMO Baseline `A$1,929,491.24` (`629.1 MWh`) (**+346,413.39**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.19 | 9.29 | -23.8% |
| QLD1 | 10.64 | 7.98 | -25.0% |
| SA1 | 27.78 | 22.43 | -19.2% |
| TAS1 | 19.46 | 13.55 | -30.4% |
| VIC1 | 23.63 | 17.18 | -27.3% |
