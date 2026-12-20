## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3160` (`v3`: 825 · `v4`: 1516 · `v5`: 819)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,349,603.73` vs AEMO Baseline `A$1,101,928.82` (**+247,674.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,326,623.36` vs AEMO Baseline `A$1,078,877.93` (**+247,745.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,853.81` vs AEMO Baseline `A$41,250.41` (**-5,396.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,364,504.15` (`564.7 MWh`) vs AEMO Baseline `A$1,129,813.64` (`611.5 MWh`) (**+234,690.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.08 | 10.79 | -28.5% |
| QLD1 | 13.01 | 9.67 | -25.7% |
| SA1 | 35.71 | 30.03 | -15.9% |
| TAS1 | 15.27 | 11.89 | -22.1% |
| VIC1 | 16.29 | 12.53 | -23.1% |
