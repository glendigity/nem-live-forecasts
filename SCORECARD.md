## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6122` (`v3`: 825 · `v4`: 1516 · `v5`: 3781)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,442,862.53` vs AEMO Baseline `A$2,039,569.87` (**+403,292.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,397,056.77` vs AEMO Baseline `A$1,996,546.70` (**+400,510.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,593.28` vs AEMO Baseline `A$70,442.46` (**-8,849.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,478,799.31` (`889.5 MWh`) vs AEMO Baseline `A$2,080,449.02` (`899.2 MWh`) (**+398,350.29**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.24 | -22.8% |
| QLD1 | 10.98 | 8.18 | -25.5% |
| SA1 | 26.76 | 21.79 | -18.6% |
| TAS1 | 19.69 | 13.67 | -30.6% |
| VIC1 | 22.89 | 16.45 | -28.1% |
