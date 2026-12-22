## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3803` (`v3`: 825 · `v4`: 1516 · `v5`: 1462)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,012.10` vs AEMO Baseline `A$1,540,115.75` (**+293,896.35**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,176.81` vs AEMO Baseline `A$1,511,377.85` (**+293,798.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,873.92` vs AEMO Baseline `A$49,935.61` (**-6,061.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,813,268.44` (`28.1 MWh`) vs AEMO Baseline `A$1,530,399.18` (`87.7 MWh`) (**+282,869.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.87 | 10.06 | -27.4% |
| QLD1 | 11.90 | 8.83 | -25.8% |
| SA1 | 35.05 | 28.86 | -17.6% |
| TAS1 | 17.81 | 13.95 | -21.7% |
| VIC1 | 27.24 | 19.39 | -28.8% |
