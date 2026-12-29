## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5650` (`v3`: 825 · `v4`: 1516 · `v5`: 3309)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,334,485.41` vs AEMO Baseline `A$1,938,871.90` (**+395,613.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,291,919.70` vs AEMO Baseline `A$1,898,938.16` (**+392,981.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,988.81` vs AEMO Baseline `A$63,932.35` (**-7,943.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,332,558.28` (`336.3 MWh`) vs AEMO Baseline `A$1,949,596.26` (`341.0 MWh`) (**+382,962.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.23 | 9.32 | -23.8% |
| QLD1 | 10.82 | 8.11 | -25.0% |
| SA1 | 27.66 | 22.33 | -19.2% |
| TAS1 | 19.64 | 13.60 | -30.7% |
| VIC1 | 24.17 | 17.36 | -28.2% |
