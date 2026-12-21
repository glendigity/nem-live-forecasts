## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3511` (`v3`: 825 · `v4`: 1516 · `v5`: 1170)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,500,019.68` vs AEMO Baseline `A$1,240,168.29` (**+259,851.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,474,596.77` vs AEMO Baseline `A$1,214,895.50` (**+259,701.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,740.82` vs AEMO Baseline `A$44,737.51` (**-5,996.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,509,238.90` (`281.1 MWh`) vs AEMO Baseline `A$1,261,381.62` (`336.0 MWh`) (**+247,857.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.48 | 10.44 | -27.9% |
| QLD1 | 12.46 | 9.21 | -26.1% |
| SA1 | 34.23 | 28.18 | -17.7% |
| TAS1 | 16.32 | 12.52 | -23.3% |
| VIC1 | 17.79 | 13.12 | -26.3% |
