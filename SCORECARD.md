## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3371` (`v3`: 825 · `v4`: 1516 · `v5`: 1030)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,368,936.75` vs AEMO Baseline `A$1,118,356.18` (**+250,580.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,344,645.33` vs AEMO Baseline `A$1,094,312.99` (**+250,332.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,503.92` vs AEMO Baseline `A$43,310.68` (**-5,806.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,395,534.69` (`697.8 MWh`) vs AEMO Baseline `A$1,135,023.17` (`471.6 MWh`) (**+260,511.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.79 | 10.65 | -28.0% |
| QLD1 | 12.80 | 9.40 | -26.6% |
| SA1 | 34.39 | 28.73 | -16.5% |
| TAS1 | 14.84 | 11.52 | -22.3% |
| VIC1 | 15.73 | 12.05 | -23.4% |
