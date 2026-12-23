## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4035` (`v3`: 825 · `v4`: 1516 · `v5`: 1694)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,839,673.43` vs AEMO Baseline `A$1,544,958.78` (**+294,714.64**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,809,356.97` vs AEMO Baseline `A$1,514,893.51` (**+294,463.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,017.97` vs AEMO Baseline `A$51,116.84` (**-6,098.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,857,087.81` (`663.3 MWh`) vs AEMO Baseline `A$1,566,015.30` (`557.7 MWh`) (**+291,072.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.62 | 10.01 | -26.5% |
| QLD1 | 11.70 | 8.71 | -25.5% |
| SA1 | 33.36 | 27.54 | -17.4% |
| TAS1 | 18.83 | 13.81 | -26.7% |
| VIC1 | 25.99 | 18.62 | -28.4% |
