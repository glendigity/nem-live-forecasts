## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3359` (`v3`: 825 · `v4`: 1516 · `v5`: 1018)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,384,065.72` vs AEMO Baseline `A$1,132,175.03` (**+251,890.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,360,015.96` vs AEMO Baseline `A$1,108,348.51` (**+251,667.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,365.40` vs AEMO Baseline `A$43,167.98` (**-5,802.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,396,477.94` (`475.0 MWh`) vs AEMO Baseline `A$1,139,653.07` (`271.9 MWh`) (**+256,824.87**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.83 | 10.67 | -28.1% |
| QLD1 | 12.76 | 9.41 | -26.3% |
| SA1 | 34.36 | 28.79 | -16.2% |
| TAS1 | 14.84 | 11.53 | -22.3% |
| VIC1 | 15.74 | 12.06 | -23.4% |
