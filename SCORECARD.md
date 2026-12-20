## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3166` (`v3`: 825 · `v4`: 1516 · `v5`: 825)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,351,959.39` vs AEMO Baseline `A$1,101,928.82` (**+250,030.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,328,954.02` vs AEMO Baseline `A$1,078,877.93` (**+250,076.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,867.54` vs AEMO Baseline `A$41,275.39` (**-5,407.86**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,366,395.33` (`537.6 MWh`) vs AEMO Baseline `A$1,129,979.34` (`611.5 MWh`) (**+236,415.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.07 | 10.78 | -28.5% |
| QLD1 | 12.99 | 9.66 | -25.7% |
| SA1 | 35.66 | 29.98 | -15.9% |
| TAS1 | 15.25 | 11.88 | -22.1% |
| VIC1 | 16.26 | 12.51 | -23.1% |
