## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3964` (`v3`: 825 · `v4`: 1516 · `v5`: 1623)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,831,752.61` vs AEMO Baseline `A$1,537,299.21` (**+294,453.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,801,577.81` vs AEMO Baseline `A$1,507,383.94` (**+294,193.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,806.08` vs AEMO Baseline `A$50,899.35` (**-6,093.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,859,483.20` (`733.3 MWh`) vs AEMO Baseline `A$1,569,111.05` (`687.0 MWh`) (**+290,372.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.78 | 10.12 | -26.6% |
| QLD1 | 11.81 | 8.78 | -25.6% |
| SA1 | 33.89 | 27.94 | -17.6% |
| TAS1 | 18.05 | 13.85 | -23.3% |
| VIC1 | 26.44 | 18.93 | -28.4% |
