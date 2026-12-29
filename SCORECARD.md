## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5673` (`v3`: 825 · `v4`: 1516 · `v5`: 3332)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,017.83` vs AEMO Baseline `A$1,943,565.40` (**+392,452.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,293,403.15` vs AEMO Baseline `A$1,903,546.37` (**+389,856.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,132.33` vs AEMO Baseline `A$64,105.17` (**-7,972.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,324,223.80` (`319.6 MWh`) vs AEMO Baseline `A$1,943,061.89` (`319.3 MWh`) (**+381,161.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.20 | 9.30 | -23.8% |
| QLD1 | 10.82 | 8.11 | -25.0% |
| SA1 | 27.57 | 22.28 | -19.2% |
| TAS1 | 19.69 | 13.63 | -30.8% |
| VIC1 | 24.07 | 17.29 | -28.2% |
