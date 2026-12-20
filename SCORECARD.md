## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3083` (`v3`: 825 · `v4`: 1516 · `v5`: 742)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,304,949.63` vs AEMO Baseline `A$1,078,811.01` (**+226,138.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,282,930.35` vs AEMO Baseline `A$1,056,555.49` (**+226,374.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,834.50` vs AEMO Baseline `A$38,991.34` (**-5,156.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,320,273.56` (`397.7 MWh`) vs AEMO Baseline `A$1,091,863.53` (`446.8 MWh`) (**+228,410.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.21 | 10.83 | -28.8% |
| QLD1 | 13.14 | 9.73 | -26.0% |
| SA1 | 36.10 | 30.49 | -15.5% |
| TAS1 | 14.61 | 11.52 | -21.1% |
| VIC1 | 15.13 | 12.21 | -19.3% |
