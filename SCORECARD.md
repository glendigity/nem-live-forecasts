## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5719` (`v3`: 825 · `v4`: 1516 · `v5`: 3378)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,338,187.16` vs AEMO Baseline `A$1,944,348.62` (**+393,838.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,295,473.74` vs AEMO Baseline `A$1,904,239.14` (**+391,234.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,313.91` vs AEMO Baseline `A$64,861.26` (**-8,547.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,327,728.71` (`245.9 MWh`) vs AEMO Baseline `A$1,946,745.27` (`274.4 MWh`) (**+380,983.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.13 | 9.26 | -23.7% |
| QLD1 | 10.79 | 8.09 | -25.0% |
| SA1 | 27.41 | 22.14 | -19.2% |
| TAS1 | 19.97 | 13.76 | -31.1% |
| VIC1 | 23.89 | 17.16 | -28.2% |
