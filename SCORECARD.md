## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4272` (`v3`: 825 · `v4`: 1516 · `v5`: 1931)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,878,013.35` vs AEMO Baseline `A$1,577,111.84` (**+300,901.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,846,083.61` vs AEMO Baseline `A$1,546,062.82` (**+300,020.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,265.11` vs AEMO Baseline `A$52,414.45` (**-6,149.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,898,549.39` (`740.1 MWh`) vs AEMO Baseline `A$1,598,086.10` (`647.0 MWh`) (**+300,463.29**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.40 | 9.89 | -26.2% |
| QLD1 | 11.54 | 8.57 | -25.7% |
| SA1 | 32.06 | 26.54 | -17.2% |
| TAS1 | 19.41 | 13.78 | -29.0% |
| VIC1 | 25.12 | 18.05 | -28.1% |
