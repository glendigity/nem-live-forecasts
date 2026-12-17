## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2439` (`v3`: 825 · `v4`: 1516 · `v5`: 98)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,681.12` vs AEMO Baseline `A$952,170.15` (**+227,510.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,161,739.83` vs AEMO Baseline `A$933,924.90` (**+227,814.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,829.05` vs AEMO Baseline `A$34,679.96` (**-4,850.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,160,369.75` (`125.0 MWh`) vs AEMO Baseline `A$949,954.10` (`273.7 MWh`) (**+210,415.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.58 | 11.35 | -31.6% |
| QLD1 | 14.49 | 10.63 | -26.6% |
| SA1 | 43.37 | 36.50 | -15.8% |
| TAS1 | 15.71 | 12.13 | -22.8% |
| VIC1 | 15.97 | 12.84 | -19.6% |
