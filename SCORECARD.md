## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2410` (`v3`: 825 · `v4`: 1516 · `v5`: 69)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,323.42` vs AEMO Baseline `A$944,015.12` (**+233,308.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,571.30` vs AEMO Baseline `A$925,994.87` (**+233,576.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,642.19` vs AEMO Baseline `A$34,462.03` (**-4,819.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,155,623.65` (`179.7 MWh`) vs AEMO Baseline `A$948,397.37` (`417.4 MWh`) (**+207,226.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.68 | 11.41 | -31.6% |
| QLD1 | 14.59 | 10.70 | -26.7% |
| SA1 | 43.77 | 36.83 | -15.9% |
| TAS1 | 15.71 | 12.12 | -22.8% |
| VIC1 | 15.97 | 12.86 | -19.5% |
