## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3618` (`v3`: 825 · `v4`: 1516 · `v5`: 1277)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,522,893.93` vs AEMO Baseline `A$1,272,507.30` (**+250,386.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,496,509.35` vs AEMO Baseline `A$1,246,229.10` (**+250,280.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,330.81` vs AEMO Baseline `A$45,295.23` (**-5,964.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,539,696.28` (`458.8 MWh`) vs AEMO Baseline `A$1,282,875.72` (`299.0 MWh`) (**+256,820.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.27 | 10.27 | -28.0% |
| QLD1 | 12.20 | 9.04 | -25.9% |
| SA1 | 33.47 | 27.55 | -17.7% |
| TAS1 | 16.61 | 12.76 | -23.2% |
| VIC1 | 18.53 | 13.36 | -27.9% |
