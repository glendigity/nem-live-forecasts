## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2865` (`v3`: 825 · `v4`: 1516 · `v5`: 524)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,264,228.46` vs AEMO Baseline `A$1,035,491.37` (**+228,737.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,243,484.40` vs AEMO Baseline `A$1,014,384.64` (**+229,099.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,860.83` vs AEMO Baseline `A$37,816.55` (**-4,955.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,293,708.27` (`811.0 MWh`) vs AEMO Baseline `A$1,076,078.30` (`892.6 MWh`) (**+217,629.98**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.85 | 11.24 | -29.1% |
| QLD1 | 13.78 | 10.17 | -26.2% |
| SA1 | 38.41 | 32.42 | -15.6% |
| TAS1 | 14.94 | 11.91 | -20.3% |
| VIC1 | 15.22 | 12.51 | -17.9% |
