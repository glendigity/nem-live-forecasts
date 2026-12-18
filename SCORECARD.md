## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2518` (`v3`: 825 · `v4`: 1516 · `v5`: 177)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,014.76` vs AEMO Baseline `A$972,517.38` (**+206,497.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,717.00` vs AEMO Baseline `A$953,740.88` (**+206,976.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,530.29` vs AEMO Baseline `A$35,385.13` (**-4,854.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,182,834.25` (`240.0 MWh`) vs AEMO Baseline `A$972,135.69` (`332.9 MWh`) (**+210,698.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.26 | 11.22 | -31.0% |
| QLD1 | 14.30 | 10.48 | -26.7% |
| SA1 | 42.48 | 35.76 | -15.8% |
| TAS1 | 15.55 | 12.06 | -22.5% |
| VIC1 | 15.71 | 12.66 | -19.4% |
