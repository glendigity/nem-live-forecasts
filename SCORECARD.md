## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3324` (`v3`: 825 · `v4`: 1516 · `v5`: 983)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,813.17` vs AEMO Baseline `A$1,132,425.62` (**+253,387.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,055.08` vs AEMO Baseline `A$1,108,834.51` (**+253,220.57**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,110.00` vs AEMO Baseline `A$42,920.29` (**-5,810.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,398,343.02` (`256.3 MWh`) vs AEMO Baseline `A$1,150,899.00` (`176.1 MWh`) (**+247,444.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.76 | 10.58 | -28.3% |
| QLD1 | 12.66 | 9.40 | -25.7% |
| SA1 | 34.39 | 28.92 | -15.9% |
| TAS1 | 14.84 | 11.58 | -22.0% |
| VIC1 | 15.75 | 12.12 | -23.1% |
