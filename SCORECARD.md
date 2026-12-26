## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4736` (`v3`: 825 · `v4`: 1516 · `v5`: 2395)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,934,111.91` vs AEMO Baseline `A$1,613,114.16` (**+320,997.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,900,044.60` vs AEMO Baseline `A$1,580,317.59` (**+319,727.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,539.03` vs AEMO Baseline `A$54,719.44` (**-6,180.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,948,583.63` (`526.5 MWh`) vs AEMO Baseline `A$1,635,037.03` (`485.7 MWh`) (**+313,546.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.83 | 9.60 | -25.2% |
| QLD1 | 10.84 | 8.10 | -25.3% |
| SA1 | 29.43 | 24.43 | -17.0% |
| TAS1 | 19.62 | 13.54 | -31.0% |
| VIC1 | 23.79 | 17.07 | -28.3% |
