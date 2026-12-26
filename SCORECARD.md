## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4773` (`v3`: 825 · `v4`: 1516 · `v5`: 2432)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,938,581.66` vs AEMO Baseline `A$1,617,173.80` (**+321,407.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,903,926.11` vs AEMO Baseline `A$1,583,825.76` (**+320,100.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,985.36` vs AEMO Baseline `A$55,170.42` (**-6,185.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,975,425.49` (`951.8 MWh`) vs AEMO Baseline `A$1,657,327.22` (`860.3 MWh`) (**+318,098.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.85 | 9.63 | -25.1% |
| QLD1 | 10.86 | 8.13 | -25.2% |
| SA1 | 29.24 | 24.28 | -17.0% |
| TAS1 | 19.75 | 13.55 | -31.4% |
| VIC1 | 23.62 | 16.95 | -28.2% |
