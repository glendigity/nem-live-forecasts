## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3206` (`v3`: 825 · `v4`: 1516 · `v5`: 865)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,359,270.53` vs AEMO Baseline `A$1,103,773.64` (**+255,496.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,336,173.69` vs AEMO Baseline `A$1,080,706.09` (**+255,467.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,316.51` vs AEMO Baseline `A$41,920.47` (**-5,603.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,368,162.13` (`455.1 MWh`) vs AEMO Baseline `A$1,130,278.17` (`593.5 MWh`) (**+237,883.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.96 | 10.68 | -28.6% |
| QLD1 | 12.86 | 9.57 | -25.6% |
| SA1 | 35.31 | 29.70 | -15.9% |
| TAS1 | 15.10 | 11.79 | -22.0% |
| VIC1 | 16.10 | 12.41 | -23.0% |
