## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2859` (`v3`: 825 · `v4`: 1516 · `v5`: 518)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,264,211.20` vs AEMO Baseline `A$1,035,474.11` (**+228,737.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,243,517.14` vs AEMO Baseline `A$1,014,417.38` (**+229,099.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,835.34` vs AEMO Baseline `A$37,791.17` (**-4,955.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,281,840.90` (`781.6 MWh`) vs AEMO Baseline `A$1,064,212.56` (`863.2 MWh`) (**+217,628.34**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.88 | 11.26 | -29.1% |
| QLD1 | 13.80 | 10.18 | -26.2% |
| SA1 | 38.46 | 32.46 | -15.6% |
| TAS1 | 14.94 | 11.92 | -20.2% |
| VIC1 | 15.23 | 12.52 | -17.8% |
