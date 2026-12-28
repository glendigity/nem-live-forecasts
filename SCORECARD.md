## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5398` (`v3`: 825 · `v4`: 1516 · `v5`: 3057)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,183,381.57` vs AEMO Baseline `A$1,792,155.89` (**+391,225.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,143,769.44` vs AEMO Baseline `A$1,755,007.91` (**+388,761.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,047.56` vs AEMO Baseline `A$59,299.46` (**-7,251.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,145,857.42` (`70.5 MWh`) vs AEMO Baseline `A$1,781,885.39` (`223.8 MWh`) (**+363,972.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.32 | 9.35 | -24.2% |
| QLD1 | 10.52 | 7.94 | -24.5% |
| SA1 | 28.03 | 22.56 | -19.5% |
| TAS1 | 18.58 | 12.93 | -30.4% |
| VIC1 | 22.04 | 15.86 | -28.1% |
