## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6082` (`v3`: 825 · `v4`: 1516 · `v5`: 3741)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,413,606.57` vs AEMO Baseline `A$2,017,907.29` (**+395,699.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,368,233.69` vs AEMO Baseline `A$1,975,443.25` (**+392,790.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,188.08` vs AEMO Baseline `A$70,003.69` (**-8,815.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,442,501.38` (`557.3 MWh`) vs AEMO Baseline `A$2,046,297.97` (`450.6 MWh`) (**+396,203.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.99 | 9.23 | -23.0% |
| QLD1 | 10.96 | 8.14 | -25.7% |
| SA1 | 26.69 | 21.58 | -19.1% |
| TAS1 | 19.76 | 13.68 | -30.8% |
| VIC1 | 22.98 | 16.51 | -28.2% |
