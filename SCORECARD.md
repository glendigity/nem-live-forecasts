## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3952` (`v3`: 825 · `v4`: 1516 · `v5`: 1611)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,827,121.36` vs AEMO Baseline `A$1,534,707.06` (**+292,414.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,797,081.63` vs AEMO Baseline `A$1,504,926.59` (**+292,155.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,735.12` vs AEMO Baseline `A$50,827.14` (**-6,092.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,851,162.53` (`659.0 MWh`) vs AEMO Baseline `A$1,561,233.69` (`596.1 MWh`) (**+289,928.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.76 | 10.08 | -26.7% |
| QLD1 | 11.82 | 8.79 | -25.6% |
| SA1 | 33.93 | 27.98 | -17.5% |
| TAS1 | 17.93 | 13.85 | -22.8% |
| VIC1 | 26.48 | 18.94 | -28.5% |
