## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4254` (`v3`: 825 · `v4`: 1516 · `v5`: 1913)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,874,359.00` vs AEMO Baseline `A$1,576,566.24` (**+297,792.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,842,539.06` vs AEMO Baseline `A$1,545,599.57` (**+296,939.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,215.57` vs AEMO Baseline `A$52,366.00` (**-6,150.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,891,137.39` (`789.4 MWh`) vs AEMO Baseline `A$1,588,130.56` (`604.5 MWh`) (**+303,006.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.44 | 9.92 | -26.2% |
| QLD1 | 11.57 | 8.59 | -25.7% |
| SA1 | 32.16 | 26.63 | -17.2% |
| TAS1 | 19.47 | 13.82 | -29.0% |
| VIC1 | 25.20 | 18.10 | -28.2% |
