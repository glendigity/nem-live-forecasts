## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3861` (`v3`: 825 · `v4`: 1516 · `v5`: 1520)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,829,774.07` vs AEMO Baseline `A$1,543,923.38` (**+285,850.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,800,530.64` vs AEMO Baseline `A$1,514,940.68` (**+285,589.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,287.93` vs AEMO Baseline `A$50,360.30` (**-6,072.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,836,234.01` (`237.5 MWh`) vs AEMO Baseline `A$1,546,533.35` (`73.0 MWh`) (**+289,700.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.76 | 10.00 | -27.3% |
| QLD1 | 11.82 | 8.79 | -25.7% |
| SA1 | 34.60 | 28.53 | -17.5% |
| TAS1 | 17.69 | 13.88 | -21.5% |
| VIC1 | 26.93 | 19.21 | -28.7% |
