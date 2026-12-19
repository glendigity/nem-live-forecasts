## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2797` (`v3`: 825 · `v4`: 1516 · `v5`: 456)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,261,900.96` vs AEMO Baseline `A$1,038,858.23` (**+223,042.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,241,740.50` vs AEMO Baseline `A$1,018,398.11` (**+223,342.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,211.49` vs AEMO Baseline `A$37,121.37` (**-4,909.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,263,740.17` (`306.4 MWh`) vs AEMO Baseline `A$1,045,014.77` (`313.2 MWh`) (**+218,725.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.04 | 11.25 | -29.9% |
| QLD1 | 13.92 | 10.21 | -26.7% |
| SA1 | 39.16 | 33.00 | -15.7% |
| TAS1 | 15.08 | 11.97 | -20.6% |
| VIC1 | 15.45 | 12.64 | -18.2% |
