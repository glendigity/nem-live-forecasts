## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3911` (`v3`: 825 · `v4`: 1516 · `v5`: 1570)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,822,432.30` vs AEMO Baseline `A$1,537,265.25` (**+285,167.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,792,756.79` vs AEMO Baseline `A$1,507,951.71` (**+284,805.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,537.43` vs AEMO Baseline `A$50,613.02` (**-6,075.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,846,969.39` (`574.0 MWh`) vs AEMO Baseline `A$1,557,113.86` (`299.4 MWh`) (**+289,855.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.71 | 10.02 | -26.9% |
| QLD1 | 11.77 | 8.75 | -25.6% |
| SA1 | 34.20 | 28.21 | -17.5% |
| TAS1 | 17.79 | 13.86 | -22.1% |
| VIC1 | 26.66 | 19.02 | -28.7% |
