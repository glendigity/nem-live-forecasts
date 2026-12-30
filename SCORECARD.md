## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5900` (`v3`: 825 · `v4`: 1516 · `v5`: 3559)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,346,912.42` vs AEMO Baseline `A$1,950,249.14` (**+396,663.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,302,885.13` vs AEMO Baseline `A$1,909,056.79` (**+393,828.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,860.28` vs AEMO Baseline `A$67,472.94` (**-8,612.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,389,880.64` (`794.6 MWh`) vs AEMO Baseline `A$1,996,817.91` (`726.3 MWh`) (**+393,062.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.13 | 9.33 | -23.1% |
| QLD1 | 10.97 | 8.14 | -25.8% |
| SA1 | 27.04 | 21.88 | -19.1% |
| TAS1 | 19.96 | 13.69 | -31.4% |
| VIC1 | 23.37 | 16.79 | -28.2% |
