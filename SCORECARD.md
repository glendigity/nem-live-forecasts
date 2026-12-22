## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3791` (`v3`: 825 · `v4`: 1516 · `v5`: 1450)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,219.27` vs AEMO Baseline `A$1,541,105.07` (**+293,114.20**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,399.39` vs AEMO Baseline `A$1,512,406.33` (**+292,993.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,629.46` vs AEMO Baseline `A$49,673.43` (**-6,043.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,812,189.25` (`28.1 MWh`) vs AEMO Baseline `A$1,529,590.44` (`80.0 MWh`) (**+282,598.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.90 | 10.09 | -27.4% |
| QLD1 | 11.92 | 8.86 | -25.7% |
| SA1 | 35.14 | 28.93 | -17.7% |
| TAS1 | 17.86 | 13.99 | -21.7% |
| VIC1 | 27.32 | 19.44 | -28.8% |
