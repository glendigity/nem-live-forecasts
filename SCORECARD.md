## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5924` (`v3`: 825 · `v4`: 1516 · `v5`: 3583)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,363,251.94` vs AEMO Baseline `A$1,958,898.10` (**+404,353.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,319,091.32` vs AEMO Baseline `A$1,917,639.09` (**+401,452.23**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,372.62` vs AEMO Baseline `A$68,074.93` (**-8,702.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,393,537.77` (`666.7 MWh`) vs AEMO Baseline `A$2,000,661.67` (`670.7 MWh`) (**+392,876.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.32 | -23.1% |
| QLD1 | 11.05 | 8.21 | -25.7% |
| SA1 | 26.99 | 21.82 | -19.1% |
| TAS1 | 19.92 | 13.67 | -31.4% |
| VIC1 | 23.31 | 16.74 | -28.2% |
