## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3482` (`v3`: 825 · `v4`: 1516 · `v5`: 1141)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,495,206.80` vs AEMO Baseline `A$1,237,494.68` (**+257,712.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,469,877.63` vs AEMO Baseline `A$1,212,365.45` (**+257,512.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,682.84` vs AEMO Baseline `A$44,679.54` (**-5,996.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,506,049.39` (`349.4 MWh`) vs AEMO Baseline `A$1,258,777.40` (`424.9 MWh`) (**+247,272.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.54 | 10.50 | -27.8% |
| QLD1 | 12.54 | 9.27 | -26.1% |
| SA1 | 34.44 | 28.37 | -17.6% |
| TAS1 | 16.37 | 12.57 | -23.2% |
| VIC1 | 17.81 | 13.19 | -26.0% |
