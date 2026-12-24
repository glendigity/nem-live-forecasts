## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4174` (`v3`: 825 · `v4`: 1516 · `v5`: 1833)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,855,978.68` vs AEMO Baseline `A$1,562,006.69` (**+293,972.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,824,679.38` vs AEMO Baseline `A$1,531,531.83` (**+293,147.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,737.17` vs AEMO Baseline `A$51,875.14` (**-6,137.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,876,286.17` (`627.1 MWh`) vs AEMO Baseline `A$1,580,299.61` (`297.4 MWh`) (**+295,986.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.56 | 9.98 | -26.4% |
| QLD1 | 11.61 | 8.64 | -25.6% |
| SA1 | 32.72 | 27.07 | -17.3% |
| TAS1 | 19.46 | 13.73 | -29.4% |
| VIC1 | 25.30 | 18.15 | -28.3% |
