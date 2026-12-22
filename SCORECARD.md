## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3843` (`v3`: 825 · `v4`: 1516 · `v5`: 1502)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,829,231.37` vs AEMO Baseline `A$1,542,534.92` (**+286,696.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,800,179.60` vs AEMO Baseline `A$1,513,633.88` (**+286,545.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,186.20` vs AEMO Baseline `A$50,264.90` (**-6,078.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,837,591.97` (`194.6 MWh`) vs AEMO Baseline `A$1,553,762.74` (`94.7 MWh`) (**+283,829.23**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.80 | 10.02 | -27.4% |
| QLD1 | 11.84 | 8.80 | -25.7% |
| SA1 | 34.75 | 28.65 | -17.6% |
| TAS1 | 17.70 | 13.88 | -21.6% |
| VIC1 | 27.02 | 19.25 | -28.7% |
