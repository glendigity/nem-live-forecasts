## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2578` (`v3`: 825 · `v4`: 1516 · `v5`: 237)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,206,427.42` vs AEMO Baseline `A$971,777.84` (**+234,649.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,187,476.32` vs AEMO Baseline `A$952,569.00` (**+234,907.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,144.59` vs AEMO Baseline `A$36,025.09` (**-4,880.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,199,919.21` (`517.9 MWh`) vs AEMO Baseline `A$979,496.79` (`633.7 MWh`) (**+220,422.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.43 | 11.48 | -30.1% |
| QLD1 | 14.61 | 10.62 | -27.3% |
| SA1 | 41.53 | 35.01 | -15.7% |
| TAS1 | 15.52 | 12.12 | -21.9% |
| VIC1 | 15.53 | 12.60 | -18.8% |
