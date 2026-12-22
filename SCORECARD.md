## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3744` (`v3`: 825 · `v4`: 1516 · `v5`: 1403)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,817,372.22` vs AEMO Baseline `A$1,518,572.60` (**+298,799.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,788,749.65` vs AEMO Baseline `A$1,490,158.45` (**+298,591.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,919.17` vs AEMO Baseline `A$48,934.48` (**-6,015.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,802,341.77` (`191.9 MWh`) vs AEMO Baseline `A$1,520,420.82` (`305.1 MWh`) (**+281,920.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.99 | 10.14 | -27.5% |
| QLD1 | 11.99 | 8.89 | -25.8% |
| SA1 | 35.48 | 29.17 | -17.8% |
| TAS1 | 18.01 | 14.07 | -21.9% |
| VIC1 | 27.59 | 19.61 | -28.9% |
