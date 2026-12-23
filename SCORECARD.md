## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3958` (`v3`: 825 · `v4`: 1516 · `v5`: 1617)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,829,439.40` vs AEMO Baseline `A$1,535,778.34` (**+293,661.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,799,339.61` vs AEMO Baseline `A$1,505,929.73` (**+293,409.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,790.81` vs AEMO Baseline `A$50,884.16` (**-6,093.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,853,892.06` (`697.6 MWh`) vs AEMO Baseline `A$1,563,768.91` (`642.2 MWh`) (**+290,123.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.75 | 10.08 | -26.7% |
| QLD1 | 11.82 | 8.79 | -25.6% |
| SA1 | 33.90 | 27.96 | -17.5% |
| TAS1 | 17.96 | 13.85 | -22.9% |
| VIC1 | 26.47 | 18.95 | -28.4% |
