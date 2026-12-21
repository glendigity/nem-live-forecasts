## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3517` (`v3`: 825 · `v4`: 1516 · `v5`: 1176)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,500,118.87` vs AEMO Baseline `A$1,240,263.23` (**+259,855.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,474,663.87` vs AEMO Baseline `A$1,214,950.03` (**+259,713.85**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,749.62` vs AEMO Baseline `A$44,746.34` (**-5,996.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,513,119.54` (`296.5 MWh`) vs AEMO Baseline `A$1,265,418.62` (`359.1 MWh`) (**+247,700.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.47 | 10.42 | -28.0% |
| QLD1 | 12.44 | 9.20 | -26.1% |
| SA1 | 34.18 | 28.15 | -17.7% |
| TAS1 | 16.32 | 12.52 | -23.3% |
| VIC1 | 17.79 | 13.12 | -26.2% |
