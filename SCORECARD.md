## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4705` (`v3`: 825 · `v4`: 1516 · `v5`: 2364)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,933,099.27` vs AEMO Baseline `A$1,611,779.20` (**+321,320.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,899,165.28` vs AEMO Baseline `A$1,579,053.71` (**+320,111.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,376.64` vs AEMO Baseline `A$54,507.96` (**-6,131.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,947,541.93` (`487.2 MWh`) vs AEMO Baseline `A$1,633,561.67` (`420.1 MWh`) (**+313,980.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.90 | 9.65 | -25.2% |
| QLD1 | 10.91 | 8.14 | -25.4% |
| SA1 | 29.61 | 24.57 | -17.0% |
| TAS1 | 19.36 | 13.58 | -29.9% |
| VIC1 | 23.91 | 17.15 | -28.3% |
