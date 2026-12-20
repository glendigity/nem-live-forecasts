## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3055` (`v3`: 825 · `v4`: 1516 · `v5`: 714)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,518.52` vs AEMO Baseline `A$1,075,749.07` (**+227,769.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,582.57` vs AEMO Baseline `A$1,053,675.67` (**+227,906.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,733.14` vs AEMO Baseline `A$38,894.58` (**-5,161.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,515.63` (`320.9 MWh`) vs AEMO Baseline `A$1,089,620.00` (`345.8 MWh`) (**+228,895.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.33 | 10.90 | -28.9% |
| QLD1 | 13.23 | 9.80 | -25.9% |
| SA1 | 36.39 | 30.73 | -15.5% |
| TAS1 | 14.60 | 11.52 | -21.0% |
| VIC1 | 15.12 | 12.23 | -19.2% |
