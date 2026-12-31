## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6128` (`v3`: 825 · `v4`: 1516 · `v5`: 3787)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,445,492.70` vs AEMO Baseline `A$2,039,903.87` (**+405,588.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,399,628.61` vs AEMO Baseline `A$1,996,872.37` (**+402,756.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,633.79` vs AEMO Baseline `A$70,487.32` (**-8,853.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,480,431.27` (`893.1 MWh`) vs AEMO Baseline `A$2,081,096.45` (`890.1 MWh`) (**+399,334.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.25 | -22.7% |
| QLD1 | 10.97 | 8.18 | -25.5% |
| SA1 | 26.80 | 21.78 | -18.7% |
| TAS1 | 19.69 | 13.67 | -30.6% |
| VIC1 | 22.88 | 16.44 | -28.1% |
