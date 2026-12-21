## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3557` (`v3`: 825 · `v4`: 1516 · `v5`: 1216)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,510,677.87` vs AEMO Baseline `A$1,258,271.29` (**+252,406.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,484,940.79` vs AEMO Baseline `A$1,232,584.34` (**+252,356.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,864.77` vs AEMO Baseline `A$44,860.40` (**-5,995.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,515,978.72` (`291.5 MWh`) vs AEMO Baseline `A$1,266,006.94` (`238.0 MWh`) (**+249,971.78**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.41 | 10.34 | -28.3% |
| QLD1 | 12.33 | 9.12 | -26.0% |
| SA1 | 33.86 | 27.89 | -17.6% |
| TAS1 | 16.25 | 12.48 | -23.2% |
| VIC1 | 17.70 | 13.06 | -26.2% |
