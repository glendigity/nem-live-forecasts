## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3923` (`v3`: 825 · `v4`: 1516 · `v5`: 1582)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,824,180.35` vs AEMO Baseline `A$1,537,213.75` (**+286,966.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,794,470.04` vs AEMO Baseline `A$1,507,766.88` (**+286,703.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,582.47` vs AEMO Baseline `A$50,659.67` (**-6,077.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,846,950.91` (`555.9 MWh`) vs AEMO Baseline `A$1,555,769.25` (`388.9 MWh`) (**+291,181.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.69 | 10.01 | -26.9% |
| QLD1 | 11.75 | 8.74 | -25.6% |
| SA1 | 34.10 | 28.13 | -17.5% |
| TAS1 | 17.91 | 13.86 | -22.6% |
| VIC1 | 26.60 | 18.98 | -28.7% |
