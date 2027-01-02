## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6701` (`v3`: 825 · `v4`: 1516 · `v5`: 4360)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,641,375.70` vs AEMO Baseline `A$2,149,663.63` (**+491,712.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,591,534.70` vs AEMO Baseline `A$2,103,641.62` (**+487,893.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,877.04` vs AEMO Baseline `A$75,109.22` (**-9,232.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,558.92` (`784.2 MWh`) vs AEMO Baseline `A$2,206,340.74` (`833.0 MWh`) (**+475,218.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.48 | 8.90 | -22.5% |
| QLD1 | 10.50 | 7.83 | -25.4% |
| SA1 | 26.08 | 21.34 | -18.2% |
| TAS1 | 18.91 | 13.23 | -30.1% |
| VIC1 | 21.80 | 15.53 | -28.8% |
