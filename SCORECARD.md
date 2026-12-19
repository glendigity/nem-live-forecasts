## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2786` (`v3`: 825 · `v4`: 1516 · `v5`: 445)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,255,269.88` vs AEMO Baseline `A$1,032,818.82` (**+222,451.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,235,209.42` vs AEMO Baseline `A$1,012,467.03` (**+222,742.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,122.48` vs AEMO Baseline `A$37,032.74` (**-4,910.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,254,073.06` (`214.2 MWh`) vs AEMO Baseline `A$1,035,181.99` (`213.3 MWh`) (**+218,891.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.08 | 11.27 | -29.9% |
| QLD1 | 13.96 | 10.23 | -26.7% |
| SA1 | 39.28 | 33.09 | -15.8% |
| TAS1 | 15.12 | 11.99 | -20.7% |
| VIC1 | 15.48 | 12.65 | -18.3% |
