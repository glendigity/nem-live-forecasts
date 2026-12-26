## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4714` (`v3`: 825 · `v4`: 1516 · `v5`: 2373)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,933,640.68` vs AEMO Baseline `A$1,612,320.61` (**+321,320.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,899,690.03` vs AEMO Baseline `A$1,579,578.46` (**+320,111.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,415.93` vs AEMO Baseline `A$54,550.17` (**-6,134.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,948,105.96` (`502.6 MWh`) vs AEMO Baseline `A$1,634,128.63` (`435.5 MWh`) (**+313,977.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.88 | 9.64 | -25.2% |
| QLD1 | 10.89 | 8.13 | -25.4% |
| SA1 | 29.56 | 24.53 | -17.0% |
| TAS1 | 19.43 | 13.57 | -30.1% |
| VIC1 | 23.88 | 17.13 | -28.3% |
