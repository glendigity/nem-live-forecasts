## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4551` (`v3`: 825 · `v4`: 1516 · `v5`: 2210)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,391.69` vs AEMO Baseline `A$1,598,187.32` (**+308,204.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,204.60` vs AEMO Baseline `A$1,566,003.50` (**+307,201.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,889.89` vs AEMO Baseline `A$54,016.29` (**-6,126.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,936,624.07` (`896.0 MWh`) vs AEMO Baseline `A$1,628,730.51` (`790.3 MWh`) (**+307,893.57**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.13 | 9.82 | -25.2% |
| QLD1 | 11.13 | 8.30 | -25.4% |
| SA1 | 30.47 | 25.29 | -17.0% |
| TAS1 | 19.35 | 13.72 | -29.1% |
| VIC1 | 24.64 | 17.64 | -28.4% |
