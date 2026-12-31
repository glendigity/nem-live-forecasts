## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6225` (`v3`: 825 · `v4`: 1516 · `v5`: 3884)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,460,096.19` vs AEMO Baseline `A$2,043,489.53` (**+416,606.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,413,967.61` vs AEMO Baseline `A$2,000,262.66` (**+413,704.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,195.66` vs AEMO Baseline `A$71,053.62` (**-8,857.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,505,651.88` (`835.9 MWh`) vs AEMO Baseline `A$2,102,461.51` (`852.9 MWh`) (**+403,190.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.87 | 9.18 | -22.7% |
| QLD1 | 10.89 | 8.12 | -25.5% |
| SA1 | 26.50 | 21.55 | -18.7% |
| TAS1 | 19.46 | 13.53 | -30.5% |
| VIC1 | 22.62 | 16.26 | -28.1% |
