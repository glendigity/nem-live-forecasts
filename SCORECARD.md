## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3867` (`v3`: 825 · `v4`: 1516 · `v5`: 1526)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,827,449.83` vs AEMO Baseline `A$1,543,915.77` (**+283,534.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,798,100.57` vs AEMO Baseline `A$1,514,892.64` (**+283,207.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,334.09` vs AEMO Baseline `A$50,409.10` (**-6,075.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,842,697.11` (`306.7 MWh`) vs AEMO Baseline `A$1,557,265.59` (`96.1 MWh`) (**+285,431.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.76 | 10.01 | -27.3% |
| QLD1 | 11.82 | 8.78 | -25.7% |
| SA1 | 34.56 | 28.50 | -17.5% |
| TAS1 | 17.74 | 13.91 | -21.6% |
| VIC1 | 26.91 | 19.20 | -28.7% |
