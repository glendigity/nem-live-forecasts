## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3657` (`v3`: 825 · `v4`: 1516 · `v5`: 1316)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,573,872.15` vs AEMO Baseline `A$1,311,230.00` (**+262,642.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,546,986.74` vs AEMO Baseline `A$1,284,306.80` (**+262,679.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$40,500.17` vs AEMO Baseline `A$46,467.95` (**-5,967.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,602,555.02` (`601.1 MWh`) vs AEMO Baseline `A$1,338,899.09` (`519.1 MWh`) (**+263,655.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.17 | 10.23 | -27.8% |
| QLD1 | 12.11 | 8.98 | -25.8% |
| SA1 | 34.96 | 28.86 | -17.5% |
| TAS1 | 16.79 | 12.90 | -23.1% |
| VIC1 | 20.05 | 14.69 | -26.7% |
