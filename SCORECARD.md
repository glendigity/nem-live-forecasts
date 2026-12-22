## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3756` (`v3`: 825 · `v4`: 1516 · `v5`: 1415)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,832,546.37` vs AEMO Baseline `A$1,534,912.34` (**+297,634.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,803,786.08` vs AEMO Baseline `A$1,506,348.19` (**+297,437.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,019.89` vs AEMO Baseline `A$49,036.66` (**-6,016.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,795,273.08` (`42.5 MWh`) vs AEMO Baseline `A$1,515,210.17` (`142.4 MWh`) (**+280,062.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.96 | 10.13 | -27.4% |
| QLD1 | 11.97 | 8.88 | -25.8% |
| SA1 | 35.40 | 29.12 | -17.8% |
| TAS1 | 17.97 | 14.06 | -21.7% |
| VIC1 | 27.52 | 19.57 | -28.9% |
