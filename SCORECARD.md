## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4363` (`v3`: 825 · `v4`: 1516 · `v5`: 2022)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,886,881.02` vs AEMO Baseline `A$1,579,611.98` (**+307,269.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,854,692.95` vs AEMO Baseline `A$1,548,496.29` (**+306,196.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,579.03` vs AEMO Baseline `A$52,729.89` (**-6,150.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,897,886.74` (`476.6 MWh`) vs AEMO Baseline `A$1,598,696.33` (`591.4 MWh`) (**+299,190.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.21 | 9.76 | -26.1% |
| QLD1 | 11.41 | 8.47 | -25.7% |
| SA1 | 31.52 | 26.10 | -17.2% |
| TAS1 | 19.21 | 13.67 | -28.8% |
| VIC1 | 24.77 | 17.82 | -28.0% |
