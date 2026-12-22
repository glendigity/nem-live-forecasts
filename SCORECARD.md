## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3819` (`v3`: 825 · `v4`: 1516 · `v5`: 1478)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,672.13` vs AEMO Baseline `A$1,541,722.26` (**+292,949.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,829.75` vs AEMO Baseline `A$1,512,928.30` (**+292,901.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,012.04` vs AEMO Baseline `A$50,097.59` (**-6,085.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,816,892.54` (`20.4 MWh`) vs AEMO Baseline `A$1,533,516.07` (`60.4 MWh`) (**+283,376.47**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.83 | 10.04 | -27.4% |
| QLD1 | 11.87 | 8.81 | -25.8% |
| SA1 | 34.93 | 28.78 | -17.6% |
| TAS1 | 17.75 | 13.92 | -21.6% |
| VIC1 | 27.14 | 19.33 | -28.8% |
