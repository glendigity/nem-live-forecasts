## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5404` (`v3`: 825 · `v4`: 1516 · `v5`: 3063)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,478.31` vs AEMO Baseline `A$1,802,059.00` (**+388,419.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,810.53` vs AEMO Baseline `A$1,764,836.02` (**+385,974.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,060.97` vs AEMO Baseline `A$59,317.01` (**-7,256.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,135,365.48` (`10.2 MWh`) vs AEMO Baseline `A$1,775,865.69` (`142.4 MWh`) (**+359,499.80**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.32 | 9.34 | -24.1% |
| QLD1 | 10.51 | 7.93 | -24.5% |
| SA1 | 28.00 | 22.54 | -19.5% |
| TAS1 | 18.57 | 12.93 | -30.4% |
| VIC1 | 22.03 | 15.86 | -28.0% |
