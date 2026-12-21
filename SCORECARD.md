## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3535` (`v3`: 825 · `v4`: 1516 · `v5`: 1194)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,500,901.22` vs AEMO Baseline `A$1,243,340.85` (**+257,560.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,475,371.22` vs AEMO Baseline `A$1,217,953.90` (**+257,417.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,780.81` vs AEMO Baseline `A$44,778.40` (**-5,997.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,514,362.25` (`348.9 MWh`) vs AEMO Baseline `A$1,265,607.04` (`346.0 MWh`) (**+248,755.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.44 | 10.38 | -28.1% |
| QLD1 | 12.38 | 9.16 | -26.0% |
| SA1 | 34.03 | 28.03 | -17.6% |
| TAS1 | 16.27 | 12.49 | -23.2% |
| VIC1 | 17.74 | 13.09 | -26.2% |
