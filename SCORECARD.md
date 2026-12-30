## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6023` (`v3`: 825 · `v4`: 1516 · `v5`: 3682)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,406,895.91` vs AEMO Baseline `A$2,007,378.10` (**+399,517.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,362,163.37` vs AEMO Baseline `A$1,965,574.92` (**+396,588.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,784.37` vs AEMO Baseline `A$69,606.60` (**-8,822.24**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,411,360.75` (`230.3 MWh`) vs AEMO Baseline `A$2,013,761.59` (`97.2 MWh`) (**+397,599.16**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.24 | -23.3% |
| QLD1 | 10.96 | 8.14 | -25.7% |
| SA1 | 26.70 | 21.59 | -19.1% |
| TAS1 | 19.74 | 13.56 | -31.3% |
| VIC1 | 23.08 | 16.57 | -28.2% |
