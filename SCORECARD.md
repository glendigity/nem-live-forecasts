## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5183` (`v3`: 825 · `v4`: 1516 · `v5`: 2842)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,109,593.77` vs AEMO Baseline `A$1,735,597.28` (**+373,996.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,071,719.73` vs AEMO Baseline `A$1,699,734.11` (**+371,985.63**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,944.66` vs AEMO Baseline `A$58,004.97` (**-7,060.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,086,611.65` (`181.3 MWh`) vs AEMO Baseline `A$1,743,929.31` (`377.0 MWh`) (**+342,682.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.47 | 9.40 | -24.6% |
| QLD1 | 10.56 | 7.93 | -24.9% |
| SA1 | 27.79 | 23.00 | -17.3% |
| TAS1 | 18.89 | 13.11 | -30.6% |
| VIC1 | 22.51 | 16.20 | -28.0% |
