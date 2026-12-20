## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3131` (`v3`: 825 · `v4`: 1516 · `v5`: 790)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,316,811.22` vs AEMO Baseline `A$1,083,455.37` (**+233,355.85**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,294,130.86` vs AEMO Baseline `A$1,060,562.82` (**+233,568.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$34,892.41` vs AEMO Baseline `A$39,970.80` (**-5,078.39**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,362,317.74` (`890.1 MWh`) vs AEMO Baseline `A$1,124,776.37` (`783.3 MWh`) (**+237,541.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.17 | 10.86 | -28.4% |
| QLD1 | 13.10 | 9.73 | -25.7% |
| SA1 | 35.86 | 30.23 | -15.7% |
| TAS1 | 15.31 | 11.90 | -22.3% |
| VIC1 | 16.34 | 12.56 | -23.1% |
