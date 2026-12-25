## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4513` (`v3`: 825 · `v4`: 1516 · `v5`: 2172)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,938.38` vs AEMO Baseline `A$1,595,612.16` (**+310,326.22**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,926.29` vs AEMO Baseline `A$1,563,620.00` (**+309,306.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,678.22` vs AEMO Baseline `A$53,804.48` (**-6,126.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,922,094.29` (`784.8 MWh`) vs AEMO Baseline `A$1,618,283.38` (`647.0 MWh`) (**+303,810.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.84 | -25.1% |
| QLD1 | 11.13 | 8.32 | -25.3% |
| SA1 | 30.68 | 25.47 | -17.0% |
| TAS1 | 19.40 | 13.76 | -29.1% |
| VIC1 | 24.77 | 17.73 | -28.4% |
