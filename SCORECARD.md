## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3184` (`v3`: 825 · `v4`: 1516 · `v5`: 843)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,357,953.03` vs AEMO Baseline `A$1,103,773.64` (**+254,179.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,334,889.53` vs AEMO Baseline `A$1,080,706.09` (**+254,183.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,190.08` vs AEMO Baseline `A$41,782.78` (**-5,592.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,365,076.91` (`474.6 MWh`) vs AEMO Baseline `A$1,129,268.78` (`593.5 MWh`) (**+235,808.13**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.02 | 10.73 | -28.6% |
| QLD1 | 12.94 | 9.62 | -25.7% |
| SA1 | 35.50 | 29.85 | -15.9% |
| TAS1 | 15.20 | 11.86 | -22.0% |
| VIC1 | 16.20 | 12.47 | -23.0% |
