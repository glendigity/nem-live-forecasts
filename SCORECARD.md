## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3423` (`v3`: 825 · `v4`: 1516 · `v5`: 1082)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,400,321.82` vs AEMO Baseline `A$1,121,104.48` (**+279,217.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,375,455.19` vs AEMO Baseline `A$1,096,455.89` (**+278,999.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,589.44` vs AEMO Baseline `A$44,533.61` (**-5,944.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,431,226.76` (`717.3 MWh`) vs AEMO Baseline `A$1,165,796.31` (`712.1 MWh`) (**+265,430.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.64 | 10.59 | -27.6% |
| QLD1 | 12.69 | 9.36 | -26.2% |
| SA1 | 34.67 | 28.60 | -17.5% |
| TAS1 | 15.35 | 11.87 | -22.7% |
| VIC1 | 16.33 | 12.54 | -23.2% |
