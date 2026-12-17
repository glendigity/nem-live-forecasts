## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2473` (`v3`: 825 · `v4`: 1516 · `v5`: 132)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,174,493.39` vs AEMO Baseline `A$953,376.00` (**+221,117.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,156,345.63` vs AEMO Baseline `A$934,955.76` (**+221,389.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,022.96` vs AEMO Baseline `A$34,903.22` (**-4,880.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,177,397.65` (`101.7 MWh`) vs AEMO Baseline `A$960,400.13` (`117.3 MWh`) (**+216,997.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.45 | 11.30 | -31.3% |
| QLD1 | 14.34 | 10.54 | -26.5% |
| SA1 | 43.01 | 36.18 | -15.9% |
| TAS1 | 15.60 | 12.05 | -22.8% |
| VIC1 | 15.85 | 12.73 | -19.7% |
