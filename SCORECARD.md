## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5809` (`v3`: 825 · `v4`: 1516 · `v5`: 3468)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,334,872.15` vs AEMO Baseline `A$1,944,004.68` (**+390,867.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,291,899.08` vs AEMO Baseline `A$1,903,756.22` (**+388,142.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$57,677.65` vs AEMO Baseline `A$66,285.10` (**-8,607.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,340,078.73` (`274.1 MWh`) vs AEMO Baseline `A$1,957,505.12` (`240.7 MWh`) (**+382,573.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.25 | -23.2% |
| QLD1 | 10.71 | 8.04 | -25.0% |
| SA1 | 27.38 | 22.13 | -19.2% |
| TAS1 | 20.01 | 13.70 | -31.6% |
| VIC1 | 23.60 | 16.96 | -28.1% |
