## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4489` (`v3`: 825 · `v4`: 1516 · `v5`: 2148)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,260.94` vs AEMO Baseline `A$1,596,349.65` (**+309,911.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,407.18` vs AEMO Baseline `A$1,564,490.83` (**+308,916.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,410.92` vs AEMO Baseline `A$53,537.36` (**-6,126.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,921,620.06` (`638.9 MWh`) vs AEMO Baseline `A$1,618,041.02` (`524.1 MWh`) (**+303,579.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.13 | 9.82 | -25.2% |
| QLD1 | 11.18 | 8.34 | -25.4% |
| SA1 | 30.84 | 25.59 | -17.0% |
| TAS1 | 19.43 | 13.73 | -29.3% |
| VIC1 | 24.86 | 17.79 | -28.4% |
