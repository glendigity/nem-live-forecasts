## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3797` (`v3`: 825 · `v4`: 1516 · `v5`: 1456)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,012.10` vs AEMO Baseline `A$1,539,179.60` (**+294,832.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,176.81` vs AEMO Baseline `A$1,510,455.86` (**+294,720.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,741.40` vs AEMO Baseline `A$49,799.13` (**-6,057.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,809,659.96` (`28.1 MWh`) vs AEMO Baseline `A$1,527,435.19` (`103.1 MWh`) (**+282,224.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.89 | 10.08 | -27.4% |
| QLD1 | 11.91 | 8.85 | -25.7% |
| SA1 | 35.09 | 28.90 | -17.7% |
| TAS1 | 17.83 | 13.97 | -21.7% |
| VIC1 | 27.28 | 19.42 | -28.8% |
