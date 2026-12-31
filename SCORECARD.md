## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6134` (`v3`: 825 · `v4`: 1516 · `v5`: 3793)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,449,610.05` vs AEMO Baseline `A$2,040,556.34` (**+409,053.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,403,659.68` vs AEMO Baseline `A$1,997,483.17` (**+406,176.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,649.12` vs AEMO Baseline `A$70,505.00` (**-8,855.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,476,661.88` (`922.5 MWh`) vs AEMO Baseline `A$2,079,358.09` (`911.8 MWh`) (**+397,303.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.98 | 9.26 | -22.7% |
| QLD1 | 10.98 | 8.18 | -25.4% |
| SA1 | 26.79 | 21.79 | -18.7% |
| TAS1 | 19.69 | 13.68 | -30.5% |
| VIC1 | 22.89 | 16.44 | -28.2% |
