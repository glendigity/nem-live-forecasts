## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5368` (`v3`: 825 · `v4`: 1516 · `v5`: 3027)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,149,573.15` vs AEMO Baseline `A$1,760,230.27` (**+389,342.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,110,252.27` vs AEMO Baseline `A$1,723,332.29` (**+386,919.98**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,009.59` vs AEMO Baseline `A$59,204.44` (**-7,194.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,146,427.51` (`353.0 MWh`) vs AEMO Baseline `A$1,782,960.19` (`494.9 MWh`) (**+363,467.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.35 | 9.37 | -24.1% |
| QLD1 | 10.54 | 7.95 | -24.6% |
| SA1 | 28.09 | 22.64 | -19.4% |
| TAS1 | 18.60 | 12.97 | -30.3% |
| VIC1 | 22.09 | 15.91 | -28.0% |
