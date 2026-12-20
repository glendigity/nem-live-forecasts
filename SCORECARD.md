## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3049` (`v3`: 825 · `v4`: 1516 · `v5`: 708)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,351.87` vs AEMO Baseline `A$1,075,641.75` (**+227,710.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,440.92` vs AEMO Baseline `A$1,053,576.69` (**+227,864.23**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,717.36` vs AEMO Baseline `A$38,878.74` (**-5,161.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,357.81` (`297.8 MWh`) vs AEMO Baseline `A$1,089,504.96` (`338.1 MWh`) (**+228,852.85**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.35 | 10.91 | -28.9% |
| QLD1 | 13.25 | 9.81 | -25.9% |
| SA1 | 36.45 | 30.78 | -15.6% |
| TAS1 | 14.58 | 11.54 | -20.8% |
| VIC1 | 15.11 | 12.24 | -19.0% |
