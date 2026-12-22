## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3738` (`v3`: 825 · `v4`: 1516 · `v5`: 1397)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,817,372.22` vs AEMO Baseline `A$1,518,572.60` (**+298,799.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,788,749.65` vs AEMO Baseline `A$1,490,158.45` (**+298,591.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,847.16` vs AEMO Baseline `A$48,862.47` (**-6,015.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,798,541.88` (`191.9 MWh`) vs AEMO Baseline `A$1,517,999.06` (`305.1 MWh`) (**+280,542.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.00 | 10.15 | -27.5% |
| QLD1 | 12.00 | 8.90 | -25.8% |
| SA1 | 35.52 | 29.22 | -17.7% |
| TAS1 | 18.02 | 14.08 | -21.9% |
| VIC1 | 27.62 | 19.64 | -28.9% |
