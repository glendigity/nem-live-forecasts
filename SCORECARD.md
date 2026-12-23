## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4029` (`v3`: 825 · `v4`: 1516 · `v5`: 1688)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,839,673.43` vs AEMO Baseline `A$1,545,125.28` (**+294,548.14**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,809,356.97` vs AEMO Baseline `A$1,515,076.68` (**+294,280.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,997.20` vs AEMO Baseline `A$51,094.99` (**-6,097.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,857,089.00` (`663.3 MWh`) vs AEMO Baseline `A$1,566,265.14` (`575.8 MWh`) (**+290,823.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.63 | 10.02 | -26.5% |
| QLD1 | 11.71 | 8.72 | -25.5% |
| SA1 | 33.40 | 27.57 | -17.5% |
| TAS1 | 18.72 | 13.82 | -26.2% |
| VIC1 | 26.03 | 18.65 | -28.4% |
