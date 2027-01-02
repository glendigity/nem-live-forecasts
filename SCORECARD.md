## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6718` (`v3`: 825 · `v4`: 1516 · `v5`: 4377)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,644,311.17` vs AEMO Baseline `A$2,149,663.63` (**+494,647.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,594,428.50` vs AEMO Baseline `A$2,103,641.62` (**+490,786.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,914.02` vs AEMO Baseline `A$75,143.41` (**-9,229.39**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,463.63` (`739.0 MWh`) vs AEMO Baseline `A$2,205,573.80` (`833.0 MWh`) (**+475,889.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.46 | 8.89 | -22.5% |
| QLD1 | 10.49 | 7.82 | -25.4% |
| SA1 | 26.03 | 21.29 | -18.2% |
| TAS1 | 18.87 | 13.20 | -30.1% |
| VIC1 | 21.76 | 15.50 | -28.8% |
