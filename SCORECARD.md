## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3277` (`v3`: 825 · `v4`: 1516 · `v5`: 936)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,386,452.74` vs AEMO Baseline `A$1,125,178.24` (**+261,274.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,995.49` vs AEMO Baseline `A$1,101,835.69` (**+261,159.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,944.23` vs AEMO Baseline `A$42,719.97` (**-5,775.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,375,820.37` (`97.7 MWh`) vs AEMO Baseline `A$1,133,459.50` (`311.9 MWh`) (**+242,360.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.79 | 10.54 | -28.7% |
| QLD1 | 12.69 | 9.43 | -25.6% |
| SA1 | 34.70 | 29.18 | -15.9% |
| TAS1 | 14.89 | 11.60 | -22.1% |
| VIC1 | 15.88 | 12.22 | -23.1% |
