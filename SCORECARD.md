## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2665` (`v3`: 825 · `v4`: 1516 · `v5`: 324)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,241,070.84` vs AEMO Baseline `A$1,009,584.42` (**+231,486.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,221,439.96` vs AEMO Baseline `A$989,803.50` (**+231,636.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,417.73` vs AEMO Baseline `A$36,339.53` (**-4,921.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,212,729.20` (`78.2 MWh`) vs AEMO Baseline `A$998,438.12` (`213.8 MWh`) (**+214,291.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.30 | 11.36 | -30.3% |
| QLD1 | 14.35 | 10.48 | -27.0% |
| SA1 | 40.71 | 34.13 | -16.2% |
| TAS1 | 15.41 | 12.01 | -22.0% |
| VIC1 | 15.53 | 12.53 | -19.4% |
