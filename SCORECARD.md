## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6366` (`v3`: 825 · `v4`: 1516 · `v5`: 4025)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,543,117.67` vs AEMO Baseline `A$2,097,439.87` (**+445,677.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,495,450.08` vs AEMO Baseline `A$2,053,150.75` (**+442,299.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,413.92` vs AEMO Baseline `A$72,293.70` (**-8,879.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,558,864.00` (`800.5 MWh`) vs AEMO Baseline `A$2,125,444.45` (`661.7 MWh`) (**+433,419.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.76 | 9.10 | -22.6% |
| QLD1 | 10.77 | 8.02 | -25.6% |
| SA1 | 26.61 | 21.55 | -19.0% |
| TAS1 | 19.32 | 13.50 | -30.1% |
| VIC1 | 22.51 | 16.06 | -28.7% |
