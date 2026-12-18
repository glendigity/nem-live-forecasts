## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2637` (`v3`: 825 · `v4`: 1516 · `v5`: 296)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,222,873.79` vs AEMO Baseline `A$985,015.87` (**+237,857.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,203,533.98` vs AEMO Baseline `A$965,515.37` (**+238,018.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,359.16` vs AEMO Baseline `A$36,271.17` (**-4,912.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,214,870.48` (`327.0 MWh`) vs AEMO Baseline `A$996,060.44` (`501.2 MWh`) (**+218,810.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.35 | 11.40 | -30.2% |
| QLD1 | 14.45 | 10.53 | -27.1% |
| SA1 | 40.79 | 34.36 | -15.8% |
| TAS1 | 15.42 | 12.03 | -22.0% |
| VIC1 | 15.44 | 12.50 | -19.0% |
