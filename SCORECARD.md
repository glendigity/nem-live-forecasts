## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2877` (`v3`: 825 · `v4`: 1516 · `v5`: 536)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,267,543.97` vs AEMO Baseline `A$1,036,378.69` (**+231,165.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,246,749.91` vs AEMO Baseline `A$1,015,255.29` (**+231,494.62**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,885.61` vs AEMO Baseline `A$37,846.41` (**-4,960.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,297,187.29` (`756.8 MWh`) vs AEMO Baseline `A$1,080,082.63` (`874.5 MWh`) (**+217,104.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.81 | 11.21 | -29.1% |
| QLD1 | 13.74 | 10.13 | -26.2% |
| SA1 | 38.29 | 32.30 | -15.6% |
| TAS1 | 14.91 | 11.89 | -20.3% |
| VIC1 | 15.19 | 12.49 | -17.8% |
