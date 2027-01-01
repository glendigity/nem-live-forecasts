## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6515` (`v3`: 825 · `v4`: 1516 · `v5`: 4174)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,576,951.15` vs AEMO Baseline `A$2,113,677.83` (**+463,273.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,528,623.00` vs AEMO Baseline `A$2,068,857.83` (**+459,765.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,463.20` vs AEMO Baseline `A$73,276.65` (**-8,813.45**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,595,469.52` (`506.5 MWh`) vs AEMO Baseline `A$2,152,121.16` (`599.3 MWh`) (**+443,348.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.60 | 8.98 | -22.7% |
| QLD1 | 10.63 | 7.93 | -25.4% |
| SA1 | 26.16 | 21.16 | -19.1% |
| TAS1 | 19.04 | 13.31 | -30.1% |
| VIC1 | 22.17 | 15.80 | -28.7% |
