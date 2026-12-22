## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3814` (`v3`: 825 · `v4`: 1516 · `v5`: 1473)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,672.13` vs AEMO Baseline `A$1,540,832.60` (**+293,839.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,829.75` vs AEMO Baseline `A$1,512,052.81` (**+293,776.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,990.53` vs AEMO Baseline `A$50,067.02` (**-6,076.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,809,304.86` (`20.4 MWh`) vs AEMO Baseline `A$1,526,581.88` (`75.7 MWh`) (**+282,722.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.84 | 10.05 | -27.4% |
| QLD1 | 11.88 | 8.82 | -25.8% |
| SA1 | 34.97 | 28.81 | -17.6% |
| TAS1 | 17.77 | 13.93 | -21.6% |
| VIC1 | 27.17 | 19.35 | -28.8% |
