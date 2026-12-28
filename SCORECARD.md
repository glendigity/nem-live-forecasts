## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5452` (`v3`: 825 · `v4`: 1516 · `v5`: 3111)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,395.63` vs AEMO Baseline `A$1,814,053.28` (**+376,342.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,420.13` vs AEMO Baseline `A$1,776,557.96` (**+373,862.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,248.72` vs AEMO Baseline `A$59,557.11` (**-7,308.39**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,173,914.03` (`127.9 MWh`) vs AEMO Baseline `A$1,812,602.59` (`164.7 MWh`) (**+361,311.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.27 | 9.32 | -24.1% |
| QLD1 | 10.48 | 7.92 | -24.4% |
| SA1 | 27.83 | 22.46 | -19.3% |
| TAS1 | 18.60 | 12.95 | -30.4% |
| VIC1 | 22.09 | 15.92 | -27.9% |
