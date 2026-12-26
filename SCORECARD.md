## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4923` (`v3`: 825 · `v4`: 1516 · `v5`: 2582)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,018,514.53` vs AEMO Baseline `A$1,670,919.33` (**+347,595.20**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,982,809.07` vs AEMO Baseline `A$1,636,829.63` (**+345,979.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,396.99` vs AEMO Baseline `A$55,673.64` (**-6,276.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,013,163.69` (`17.6 MWh`) vs AEMO Baseline `A$1,679,870.54` (`206.4 MWh`) (**+333,293.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.67 | 9.50 | -25.0% |
| QLD1 | 10.73 | 8.01 | -25.4% |
| SA1 | 28.67 | 23.78 | -17.1% |
| TAS1 | 19.36 | 13.31 | -31.2% |
| VIC1 | 23.17 | 16.64 | -28.2% |
