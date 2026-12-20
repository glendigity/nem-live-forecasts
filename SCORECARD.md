## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3107` (`v3`: 825 · `v4`: 1516 · `v5`: 766)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,316,517.25` vs AEMO Baseline `A$1,085,617.79` (**+230,899.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,294,114.64` vs AEMO Baseline `A$1,063,118.38` (**+230,996.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$34,096.20` vs AEMO Baseline `A$39,246.64` (**-5,150.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,338,401.44` (`734.4 MWh`) vs AEMO Baseline `A$1,105,342.81` (`588.0 MWh`) (**+233,058.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.16 | 10.82 | -28.7% |
| QLD1 | 13.10 | 9.70 | -26.0% |
| SA1 | 35.91 | 30.34 | -15.5% |
| TAS1 | 15.26 | 11.87 | -22.2% |
| VIC1 | 16.30 | 12.57 | -22.9% |
