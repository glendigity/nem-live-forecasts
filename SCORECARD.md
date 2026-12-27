## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5076` (`v3`: 825 · `v4`: 1516 · `v5`: 2735)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,040,938.33` vs AEMO Baseline `A$1,689,552.90` (**+351,385.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,003,671.18` vs AEMO Baseline `A$1,654,089.73` (**+349,581.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,559.44` vs AEMO Baseline `A$57,084.54` (**-6,525.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,088,732.97` (`822.8 MWh`) vs AEMO Baseline `A$1,743,998.23` (`810.8 MWh`) (**+344,734.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.56 | 9.47 | -24.7% |
| QLD1 | 10.66 | 8.00 | -24.9% |
| SA1 | 28.05 | 23.29 | -17.0% |
| TAS1 | 19.09 | 13.25 | -30.6% |
| VIC1 | 22.71 | 16.38 | -27.9% |
