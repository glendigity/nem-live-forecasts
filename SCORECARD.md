## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4461` (`v3`: 825 · `v4`: 1516 · `v5`: 2120)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,609.19` vs AEMO Baseline `A$1,594,785.73` (**+310,823.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,822.10` vs AEMO Baseline `A$1,562,976.91` (**+309,845.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,174.51` vs AEMO Baseline `A$53,300.34` (**-6,125.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,921,617.72` (`577.4 MWh`) vs AEMO Baseline `A$1,616,327.14` (`478.0 MWh`) (**+305,290.57**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.79 | -25.5% |
| QLD1 | 11.24 | 8.38 | -25.5% |
| SA1 | 30.98 | 25.69 | -17.1% |
| TAS1 | 19.45 | 13.72 | -29.4% |
| VIC1 | 24.82 | 17.76 | -28.4% |
