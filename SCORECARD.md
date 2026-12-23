## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4017` (`v3`: 825 · `v4`: 1516 · `v5`: 1676)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,833,347.36` vs AEMO Baseline `A$1,538,799.21` (**+294,548.14**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,803,097.56` vs AEMO Baseline `A$1,508,817.27` (**+294,280.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,961.15` vs AEMO Baseline `A$51,058.93` (**-6,097.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,857,332.10` (`735.6 MWh`) vs AEMO Baseline `A$1,566,518.69` (`648.1 MWh`) (**+290,813.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.66 | 10.04 | -26.5% |
| QLD1 | 11.72 | 8.73 | -25.5% |
| SA1 | 33.49 | 27.64 | -17.5% |
| TAS1 | 18.53 | 13.84 | -25.3% |
| VIC1 | 26.11 | 18.70 | -28.4% |
