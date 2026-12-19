## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2774` (`v3`: 825 · `v4`: 1516 · `v5`: 433)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,250,126.05` vs AEMO Baseline `A$1,028,187.17` (**+221,938.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,230,132.25` vs AEMO Baseline `A$1,007,902.05` (**+222,230.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,025.37` vs AEMO Baseline `A$36,941.13` (**-4,915.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,252,436.89` (`169.5 MWh`) vs AEMO Baseline `A$1,033,629.90` (`151.9 MWh`) (**+218,806.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.10 | 11.27 | -30.0% |
| QLD1 | 13.99 | 10.24 | -26.7% |
| SA1 | 39.37 | 33.16 | -15.8% |
| TAS1 | 15.12 | 12.00 | -20.7% |
| VIC1 | 15.49 | 12.66 | -18.2% |
