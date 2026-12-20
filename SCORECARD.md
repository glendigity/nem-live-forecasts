## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3125` (`v3`: 825 · `v4`: 1516 · `v5`: 784)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,316,811.22` vs AEMO Baseline `A$1,083,665.40` (**+233,145.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,294,130.86` vs AEMO Baseline `A$1,060,806.18` (**+233,324.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$34,420.77` vs AEMO Baseline `A$39,579.76` (**-5,158.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,361,471.47` (`890.1 MWh`) vs AEMO Baseline `A$1,124,565.23` (`786.0 MWh`) (**+236,906.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.18 | 10.87 | -28.4% |
| QLD1 | 13.11 | 9.74 | -25.7% |
| SA1 | 35.84 | 30.27 | -15.5% |
| TAS1 | 15.31 | 11.91 | -22.2% |
| VIC1 | 16.31 | 12.57 | -23.0% |
