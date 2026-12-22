## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3825` (`v3`: 825 · `v4`: 1516 · `v5`: 1484)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,890.25` vs AEMO Baseline `A$1,542,599.74` (**+292,290.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,806,031.21` vs AEMO Baseline `A$1,513,780.79` (**+292,250.42**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,075.95` vs AEMO Baseline `A$50,158.91` (**-6,082.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,823,778.87` (`19.0 MWh`) vs AEMO Baseline `A$1,540,258.04` (`50.0 MWh`) (**+283,520.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.81 | 10.03 | -27.4% |
| QLD1 | 11.86 | 8.80 | -25.8% |
| SA1 | 34.88 | 28.75 | -17.6% |
| TAS1 | 17.73 | 13.90 | -21.6% |
| VIC1 | 27.11 | 19.31 | -28.8% |
