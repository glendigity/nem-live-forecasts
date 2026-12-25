## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4483` (`v3`: 825 · `v4`: 1516 · `v5`: 2142)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,248.61` vs AEMO Baseline `A$1,596,232.98` (**+310,015.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,411.51` vs AEMO Baseline `A$1,564,382.49` (**+309,029.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,371.21` vs AEMO Baseline `A$53,497.55` (**-6,126.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,921,481.73` (`623.5 MWh`) vs AEMO Baseline `A$1,617,892.76` (`516.4 MWh`) (**+303,588.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.14 | 9.81 | -25.3% |
| QLD1 | 11.19 | 8.35 | -25.4% |
| SA1 | 30.88 | 25.61 | -17.0% |
| TAS1 | 19.45 | 13.74 | -29.4% |
| VIC1 | 24.87 | 17.80 | -28.4% |
