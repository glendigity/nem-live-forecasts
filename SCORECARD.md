## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5532` (`v3`: 825 · `v4`: 1516 · `v5`: 3191)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,201,768.57` vs AEMO Baseline `A$1,828,984.03` (**+372,784.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,161,303.59` vs AEMO Baseline `A$1,791,026.29` (**+370,277.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,663.39` vs AEMO Baseline `A$60,194.43` (**-7,531.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,210,088.69` (`395.2 MWh`) vs AEMO Baseline `A$1,846,160.49` (`300.1 MWh`) (**+363,928.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.19 | 9.27 | -24.0% |
| QLD1 | 10.41 | 7.87 | -24.4% |
| SA1 | 27.90 | 22.54 | -19.2% |
| TAS1 | 19.16 | 13.19 | -31.1% |
| VIC1 | 22.34 | 16.06 | -28.1% |
