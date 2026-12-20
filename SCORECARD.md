## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3101` (`v3`: 825 · `v4`: 1516 · `v5`: 760)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,318,487.69` vs AEMO Baseline `A$1,087,989.35` (**+230,498.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,296,235.07` vs AEMO Baseline `A$1,065,625.50` (**+230,609.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,962.10` vs AEMO Baseline `A$39,118.40` (**-5,156.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,333,239.09` (`612.8 MWh`) vs AEMO Baseline `A$1,098,197.80` (`529.9 MWh`) (**+235,041.29**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.17 | 10.81 | -28.7% |
| QLD1 | 13.11 | 9.70 | -26.0% |
| SA1 | 35.93 | 30.37 | -15.5% |
| TAS1 | 15.24 | 11.85 | -22.2% |
| VIC1 | 16.13 | 12.57 | -22.1% |
