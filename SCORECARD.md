## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3394` (`v3`: 825 · `v4`: 1516 · `v5`: 1053)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,356,775.20` vs AEMO Baseline `A$1,094,985.45` (**+261,789.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,332,162.44` vs AEMO Baseline `A$1,070,528.53` (**+261,633.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,371.75` vs AEMO Baseline `A$44,186.90` (**-5,815.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,428,561.31` (`910.5 MWh`) vs AEMO Baseline `A$1,150,204.79` (`786.2 MWh`) (**+278,356.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.71 | 10.64 | -27.7% |
| QLD1 | 12.76 | 9.41 | -26.2% |
| SA1 | 34.59 | 28.65 | -17.2% |
| TAS1 | 14.94 | 11.57 | -22.6% |
| VIC1 | 15.86 | 12.18 | -23.2% |
