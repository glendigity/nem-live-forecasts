## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3681` (`v3`: 825 · `v4`: 1516 · `v5`: 1340)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,638,717.67` vs AEMO Baseline `A$1,357,056.06` (**+281,661.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,611,245.11` vs AEMO Baseline `A$1,329,533.58` (**+281,711.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$41,688.45` vs AEMO Baseline `A$47,685.15` (**-5,996.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,696,578.28` (`770.4 MWh`) vs AEMO Baseline `A$1,416,007.21` (`753.9 MWh`) (**+280,571.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.13 | 10.24 | -27.5% |
| QLD1 | 12.08 | 8.98 | -25.7% |
| SA1 | 35.34 | 29.14 | -17.5% |
| TAS1 | 17.51 | 13.59 | -22.4% |
| VIC1 | 22.05 | 16.30 | -26.1% |
