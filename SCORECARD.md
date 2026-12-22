## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3837` (`v3`: 825 · `v4`: 1516 · `v5`: 1496)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,831,734.21` vs AEMO Baseline `A$1,542,634.98` (**+289,099.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,802,782.45` vs AEMO Baseline `A$1,513,792.27` (**+288,990.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,144.28` vs AEMO Baseline `A$50,226.31` (**-6,082.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,829,509.44` (`102.4 MWh`) vs AEMO Baseline `A$1,544,743.79` (`57.6 MWh`) (**+284,765.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.80 | 10.02 | -27.4% |
| QLD1 | 11.84 | 8.79 | -25.8% |
| SA1 | 34.80 | 28.69 | -17.6% |
| TAS1 | 17.71 | 13.89 | -21.6% |
| VIC1 | 27.05 | 19.27 | -28.8% |
