## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2780` (`v3`: 825 · `v4`: 1516 · `v5`: 439)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,252,602.71` vs AEMO Baseline `A$1,030,151.65` (**+222,451.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,232,575.58` vs AEMO Baseline `A$1,009,833.19` (**+222,742.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,086.93` vs AEMO Baseline `A$36,997.37` (**-4,910.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,251,193.48` (`183.5 MWh`) vs AEMO Baseline `A$1,032,274.67` (`182.6 MWh`) (**+218,918.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.09 | 11.27 | -29.9% |
| QLD1 | 13.98 | 10.24 | -26.7% |
| SA1 | 39.32 | 33.12 | -15.7% |
| TAS1 | 15.12 | 12.00 | -20.7% |
| VIC1 | 15.49 | 12.66 | -18.3% |
