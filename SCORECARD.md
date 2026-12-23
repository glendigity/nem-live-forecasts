## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4023` (`v3`: 825 · `v4`: 1516 · `v5`: 1682)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,837,385.28` vs AEMO Baseline `A$1,542,837.13` (**+294,548.14**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,807,093.82` vs AEMO Baseline `A$1,512,813.53` (**+294,280.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,978.84` vs AEMO Baseline `A$51,076.63` (**-6,097.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,857,361.88` (`690.4 MWh`) vs AEMO Baseline `A$1,566,625.22` (`602.9 MWh`) (**+290,736.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.64 | 10.02 | -26.5% |
| QLD1 | 11.72 | 8.73 | -25.5% |
| SA1 | 33.44 | 27.60 | -17.5% |
| TAS1 | 18.61 | 13.83 | -25.7% |
| VIC1 | 26.07 | 18.67 | -28.4% |
