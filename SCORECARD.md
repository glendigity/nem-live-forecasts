## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3574` (`v3`: 825 · `v4`: 1516 · `v5`: 1233)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,512,335.75` vs AEMO Baseline `A$1,260,863.66` (**+251,472.08**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,486,442.83` vs AEMO Baseline `A$1,235,047.13` (**+251,395.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,995.88` vs AEMO Baseline `A$44,961.49` (**-5,965.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,523,215.92` (`356.6 MWh`) vs AEMO Baseline `A$1,272,946.06` (`281.3 MWh`) (**+250,269.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.37 | 10.31 | -28.3% |
| QLD1 | 12.29 | 9.10 | -26.0% |
| SA1 | 33.75 | 27.79 | -17.7% |
| TAS1 | 16.33 | 12.56 | -23.1% |
| VIC1 | 17.86 | 13.12 | -26.5% |
