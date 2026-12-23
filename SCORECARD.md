## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4082` (`v3`: 825 · `v4`: 1516 · `v5`: 1741)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,854,741.92` vs AEMO Baseline `A$1,554,550.35` (**+300,191.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,824,186.25` vs AEMO Baseline `A$1,524,335.08` (**+299,851.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,179.96` vs AEMO Baseline `A$51,286.66` (**-6,106.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,860,795.74` (`465.8 MWh`) vs AEMO Baseline `A$1,570,817.95` (`395.0 MWh`) (**+289,977.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.51 | 9.92 | -26.6% |
| QLD1 | 11.61 | 8.64 | -25.5% |
| SA1 | 33.01 | 27.27 | -17.4% |
| TAS1 | 19.41 | 13.76 | -29.1% |
| VIC1 | 25.71 | 18.42 | -28.3% |
