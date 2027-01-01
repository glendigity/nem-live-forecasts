## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6533` (`v3`: 825 · `v4`: 1516 · `v5`: 4192)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,598,233.27` vs AEMO Baseline `A$2,125,403.16` (**+472,830.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,549,557.81` vs AEMO Baseline `A$2,080,383.16` (**+469,174.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,911.61` vs AEMO Baseline `A$74,393.37` (**-9,481.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,604,954.02` (`179.9 MWh`) vs AEMO Baseline `A$2,155,352.41` (`415.9 MWh`) (**+449,601.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.62 | 8.97 | -22.8% |
| QLD1 | 10.63 | 7.92 | -25.5% |
| SA1 | 26.11 | 21.12 | -19.1% |
| TAS1 | 19.01 | 13.29 | -30.1% |
| VIC1 | 22.13 | 15.78 | -28.7% |
