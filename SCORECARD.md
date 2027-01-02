## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6644` (`v3`: 825 · `v4`: 1516 · `v5`: 4303)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,628,379.15` vs AEMO Baseline `A$2,146,221.79` (**+482,157.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,578,756.29` vs AEMO Baseline `A$2,100,299.78` (**+478,456.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,718.49` vs AEMO Baseline `A$74,947.09` (**-9,228.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,651,534.83` (`984.4 MWh`) vs AEMO Baseline `A$2,179,384.12` (`908.0 MWh`) (**+472,150.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.50 | 8.92 | -22.5% |
| QLD1 | 10.50 | 7.85 | -25.2% |
| SA1 | 26.24 | 21.48 | -18.1% |
| TAS1 | 19.00 | 13.29 | -30.1% |
| VIC1 | 21.93 | 15.63 | -28.7% |
