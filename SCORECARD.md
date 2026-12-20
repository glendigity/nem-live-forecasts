## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3043` (`v3`: 825 · `v4`: 1516 · `v5`: 702)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,518.53` vs AEMO Baseline `A$1,075,725.09` (**+227,793.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,624.25` vs AEMO Baseline `A$1,053,668.36` (**+227,955.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,696.76` vs AEMO Baseline `A$38,856.81` (**-5,160.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,373.64` (`315.9 MWh`) vs AEMO Baseline `A$1,089,197.14` (`347.1 MWh`) (**+229,176.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.37 | 10.92 | -29.0% |
| QLD1 | 13.27 | 9.83 | -25.9% |
| SA1 | 36.52 | 30.83 | -15.6% |
| TAS1 | 14.58 | 11.56 | -20.7% |
| VIC1 | 15.11 | 12.25 | -18.9% |
