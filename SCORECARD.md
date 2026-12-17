## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2399` (`v3`: 825 · `v4`: 1516 · `v5`: 58)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,172,730.67` vs AEMO Baseline `A$942,922.09` (**+229,808.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,155,084.38` vs AEMO Baseline `A$924,960.18` (**+230,124.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,566.53` vs AEMO Baseline `A$34,365.44` (**-4,798.91**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,158,399.97` (`227.6 MWh`) vs AEMO Baseline `A$948,557.97` (`413.8 MWh`) (**+209,842.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.73 | 11.44 | -31.6% |
| QLD1 | 14.62 | 10.72 | -26.7% |
| SA1 | 43.93 | 36.96 | -15.9% |
| TAS1 | 15.71 | 12.12 | -22.9% |
| VIC1 | 15.94 | 12.82 | -19.6% |
