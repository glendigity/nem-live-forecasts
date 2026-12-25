## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4607` (`v3`: 825 · `v4`: 1516 · `v5`: 2266)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,908,623.27` vs AEMO Baseline `A$1,599,680.99` (**+308,942.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,875,402.85` vs AEMO Baseline `A$1,567,463.84` (**+307,939.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,061.38` vs AEMO Baseline `A$54,187.78` (**-6,126.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,936,844.69` (`859.9 MWh`) vs AEMO Baseline `A$1,629,060.00` (`754.1 MWh`) (**+307,784.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.02 | 9.73 | -25.3% |
| QLD1 | 11.03 | 8.23 | -25.4% |
| SA1 | 30.13 | 25.01 | -17.0% |
| TAS1 | 19.19 | 13.62 | -29.0% |
| VIC1 | 24.34 | 17.43 | -28.4% |
