## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5554` (`v3`: 825 · `v4`: 1516 · `v5`: 3213)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,216,743.53` vs AEMO Baseline `A$1,843,777.13` (**+372,966.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,175,920.21` vs AEMO Baseline `A$1,805,450.22` (**+370,469.99**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$53,624.53` vs AEMO Baseline `A$61,157.05` (**-7,532.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,226,553.47` (`424.6 MWh`) vs AEMO Baseline `A$1,857,423.90` (`384.6 MWh`) (**+369,129.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.17 | 9.26 | -23.9% |
| QLD1 | 10.43 | 7.88 | -24.4% |
| SA1 | 27.83 | 22.49 | -19.2% |
| TAS1 | 19.22 | 13.29 | -30.9% |
| VIC1 | 22.66 | 16.25 | -28.3% |
