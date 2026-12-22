## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3873` (`v3`: 825 · `v4`: 1516 · `v5`: 1532)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,823,137.74` vs AEMO Baseline `A$1,542,784.97` (**+280,352.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,793,640.92` vs AEMO Baseline `A$1,513,671.43` (**+279,969.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,349.49` vs AEMO Baseline `A$50,424.33` (**-6,074.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,841,658.67` (`442.7 MWh`) vs AEMO Baseline `A$1,555,007.80` (`165.2 MWh`) (**+286,650.88**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.75 | 10.01 | -27.2% |
| QLD1 | 11.81 | 8.77 | -25.7% |
| SA1 | 34.52 | 28.46 | -17.6% |
| TAS1 | 17.82 | 13.92 | -21.9% |
| VIC1 | 26.90 | 19.18 | -28.7% |
