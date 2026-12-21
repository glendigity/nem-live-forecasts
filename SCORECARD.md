## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3365` (`v3`: 825 · `v4`: 1516 · `v5`: 1024)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,378,357.14` vs AEMO Baseline `A$1,131,018.62` (**+247,338.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,354,207.38` vs AEMO Baseline `A$1,107,167.09` (**+247,040.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,425.72` vs AEMO Baseline `A$43,234.40` (**-5,808.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,394,878.48` (`567.2 MWh`) vs AEMO Baseline `A$1,140,213.28` (`294.9 MWh`) (**+254,665.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.81 | 10.66 | -28.0% |
| QLD1 | 12.80 | 9.41 | -26.5% |
| SA1 | 34.35 | 28.75 | -16.3% |
| TAS1 | 14.83 | 11.52 | -22.3% |
| VIC1 | 15.72 | 12.05 | -23.4% |
