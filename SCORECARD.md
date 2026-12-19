## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2808` (`v3`: 825 · `v4`: 1516 · `v5`: 467)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,265,818.29` vs AEMO Baseline `A$1,042,775.56` (**+223,042.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,245,607.83` vs AEMO Baseline `A$1,022,265.44` (**+223,342.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,369.09` vs AEMO Baseline `A$37,278.62` (**-4,909.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,268,875.15` (`352.5 MWh`) vs AEMO Baseline `A$1,050,233.47` (`359.3 MWh`) (**+218,641.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.99 | 11.23 | -29.8% |
| QLD1 | 13.88 | 10.18 | -26.7% |
| SA1 | 39.05 | 32.92 | -15.7% |
| TAS1 | 15.05 | 11.96 | -20.5% |
| VIC1 | 15.41 | 12.62 | -18.1% |
