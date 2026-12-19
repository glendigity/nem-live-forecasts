## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2871` (`v3`: 825 · `v4`: 1516 · `v5`: 530)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,265,792.59` vs AEMO Baseline `A$1,036,378.69` (**+229,413.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,245,023.54` vs AEMO Baseline `A$1,015,255.29` (**+229,768.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,877.36` vs AEMO Baseline `A$37,832.68` (**-4,955.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,298,312.53` (`783.9 MWh`) vs AEMO Baseline `A$1,081,409.34` (`874.5 MWh`) (**+216,903.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.83 | 11.22 | -29.1% |
| QLD1 | 13.76 | 10.15 | -26.3% |
| SA1 | 38.36 | 32.36 | -15.7% |
| TAS1 | 14.94 | 11.90 | -20.3% |
| VIC1 | 15.22 | 12.50 | -17.9% |
