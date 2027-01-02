## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6741` (`v3`: 825 · `v4`: 1516 · `v5`: 4400)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,653,631.25` vs AEMO Baseline `A$2,149,765.29` (**+503,865.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,603,640.25` vs AEMO Baseline `A$2,103,726.62` (**+499,913.63**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,969.62` vs AEMO Baseline `A$75,202.22` (**-9,232.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,715.79` (`621.5 MWh`) vs AEMO Baseline `A$2,206,018.58` (`831.6 MWh`) (**+475,697.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.46 | 8.88 | -22.5% |
| QLD1 | 10.48 | 7.82 | -25.4% |
| SA1 | 25.96 | 21.24 | -18.2% |
| TAS1 | 18.82 | 13.16 | -30.0% |
| VIC1 | 21.71 | 15.46 | -28.8% |
