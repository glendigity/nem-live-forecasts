## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3488` (`v3`: 825 · `v4`: 1516 · `v5`: 1147)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,499,300.59` vs AEMO Baseline `A$1,235,101.37` (**+264,199.22**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,473,921.43` vs AEMO Baseline `A$1,209,947.14` (**+263,974.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,699.56` vs AEMO Baseline `A$44,696.55` (**-5,996.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,503,552.44` (`295.2 MWh`) vs AEMO Baseline `A$1,256,937.18` (`447.9 MWh`) (**+246,615.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.53 | 10.49 | -27.8% |
| QLD1 | 12.53 | 9.26 | -26.1% |
| SA1 | 34.40 | 28.33 | -17.7% |
| TAS1 | 16.35 | 12.56 | -23.2% |
| VIC1 | 17.80 | 13.17 | -26.0% |
