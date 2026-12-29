## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5629` (`v3`: 825 · `v4`: 1516 · `v5`: 3288)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,333,223.47` vs AEMO Baseline `A$1,916,689.57` (**+416,533.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,290,911.64` vs AEMO Baseline `A$1,877,033.75` (**+413,877.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,881.15` vs AEMO Baseline `A$63,826.39` (**-7,945.23**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,311,241.10` (`331.3 MWh`) vs AEMO Baseline `A$1,937,016.76` (`525.4 MWh`) (**+374,224.34**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.24 | 9.32 | -23.9% |
| QLD1 | 10.75 | 8.06 | -25.0% |
| SA1 | 27.72 | 22.38 | -19.3% |
| TAS1 | 19.64 | 13.60 | -30.7% |
| VIC1 | 24.24 | 17.40 | -28.2% |
