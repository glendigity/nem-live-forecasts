## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3318` (`v3`: 825 · `v4`: 1516 · `v5`: 977)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,825.38` vs AEMO Baseline `A$1,132,353.05` (**+253,472.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,108.96` vs AEMO Baseline `A$1,108,810.69` (**+253,298.27**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,079.39` vs AEMO Baseline `A$42,889.67` (**-5,810.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,398,265.32` (`217.9 MWh`) vs AEMO Baseline `A$1,150,329.94` (`145.3 MWh`) (**+247,935.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.75 | 10.56 | -28.4% |
| QLD1 | 12.66 | 9.41 | -25.7% |
| SA1 | 34.43 | 28.95 | -15.9% |
| TAS1 | 14.85 | 11.58 | -22.0% |
| VIC1 | 15.75 | 12.13 | -23.0% |
