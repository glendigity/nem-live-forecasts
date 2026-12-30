## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5994` (`v3`: 825 · `v4`: 1516 · `v5`: 3653)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,395,534.19` vs AEMO Baseline `A$1,975,932.94` (**+419,601.24**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,351,079.82` vs AEMO Baseline `A$1,934,511.85` (**+416,567.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,608.81` vs AEMO Baseline `A$69,424.27` (**-8,815.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,397,611.36` (`364.8 MWh`) vs AEMO Baseline `A$2,006,337.09` (`511.6 MWh`) (**+391,274.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.06 | 9.26 | -23.2% |
| QLD1 | 10.99 | 8.16 | -25.8% |
| SA1 | 26.80 | 21.66 | -19.2% |
| TAS1 | 19.80 | 13.59 | -31.4% |
| VIC1 | 23.15 | 16.63 | -28.2% |
