## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4519` (`v3`: 825 · `v4`: 1516 · `v5`: 2178)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,318.65` vs AEMO Baseline `A$1,595,798.74` (**+309,519.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,264.89` vs AEMO Baseline `A$1,563,789.92` (**+308,474.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,769.73` vs AEMO Baseline `A$53,896.16` (**-6,126.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,929,355.37` (`823.3 MWh`) vs AEMO Baseline `A$1,621,747.08` (`645.6 MWh`) (**+307,608.29**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.16 | 9.85 | -25.1% |
| QLD1 | 11.15 | 8.33 | -25.3% |
| SA1 | 30.66 | 25.44 | -17.0% |
| TAS1 | 19.43 | 13.76 | -29.2% |
| VIC1 | 24.76 | 17.72 | -28.4% |
