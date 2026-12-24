## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4404` (`v3`: 825 · `v4`: 1516 · `v5`: 2063)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,892,069.89` vs AEMO Baseline `A$1,584,030.20` (**+308,039.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,859,548.49` vs AEMO Baseline `A$1,552,397.85` (**+307,150.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,775.70` vs AEMO Baseline `A$52,900.29` (**-6,124.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,906,379.61` (`332.5 MWh`) vs AEMO Baseline `A$1,604,991.25` (`315.3 MWh`) (**+301,388.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.19 | 9.77 | -25.9% |
| QLD1 | 11.37 | 8.46 | -25.7% |
| SA1 | 31.26 | 25.89 | -17.2% |
| TAS1 | 19.17 | 13.65 | -28.8% |
| VIC1 | 24.70 | 17.75 | -28.1% |
