## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2524` (`v3`: 825 · `v4`: 1516 · `v5`: 183)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,832.24` vs AEMO Baseline `A$972,824.19` (**+205,008.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,484.48` vs AEMO Baseline `A$954,006.03` (**+205,478.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,609.79` vs AEMO Baseline `A$35,456.29` (**-4,846.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,183,838.14` (`286.1 MWh`) vs AEMO Baseline `A$975,530.83` (`371.3 MWh`) (**+208,307.31**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.24 | 11.23 | -30.8% |
| QLD1 | 14.28 | 10.46 | -26.7% |
| SA1 | 42.40 | 35.69 | -15.8% |
| TAS1 | 15.58 | 12.06 | -22.6% |
| VIC1 | 15.68 | 12.65 | -19.3% |
