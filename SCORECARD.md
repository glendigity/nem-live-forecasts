## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2676` (`v3`: 825 · `v4`: 1516 · `v5`: 335)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,357.81` vs AEMO Baseline `A$1,009,584.42` (**+232,773.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,700.68` vs AEMO Baseline `A$989,803.50` (**+232,897.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,495.05` vs AEMO Baseline `A$36,451.58` (**-4,956.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,222,773.28` (`66.4 MWh`) vs AEMO Baseline `A$1,003,831.31` (`213.8 MWh`) (**+218,941.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.26 | 11.32 | -30.4% |
| QLD1 | 14.30 | 10.44 | -27.0% |
| SA1 | 40.56 | 34.01 | -16.1% |
| TAS1 | 15.37 | 11.99 | -22.0% |
| VIC1 | 15.54 | 12.52 | -19.4% |
