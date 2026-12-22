## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3675` (`v3`: 825 · `v4`: 1516 · `v5`: 1334)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,612,328.92` vs AEMO Baseline `A$1,328,704.45` (**+283,624.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,584,998.02` vs AEMO Baseline `A$1,301,306.97` (**+283,691.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$41,548.32` vs AEMO Baseline `A$47,534.00` (**-5,985.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,660,741.87` (`790.3 MWh`) vs AEMO Baseline `A$1,375,520.54` (`789.1 MWh`) (**+285,221.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.14 | 10.24 | -27.6% |
| QLD1 | 12.08 | 8.98 | -25.7% |
| SA1 | 35.33 | 29.14 | -17.5% |
| TAS1 | 17.12 | 13.32 | -22.2% |
| VIC1 | 21.54 | 16.04 | -25.5% |
