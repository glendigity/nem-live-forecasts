## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2357` (`v3`: 825 · `v4`: 1516 · `v5`: 16)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,167,144.33` vs AEMO Baseline `A$929,249.97` (**+237,894.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,149,682.63` vs AEMO Baseline `A$911,471.39` (**+238,211.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,197.41` vs AEMO Baseline `A$33,992.15` (**-4,794.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,154,750.35` (`277.3 MWh`) vs AEMO Baseline `A$945,980.03` (`512.3 MWh`) (**+208,770.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.67 | 11.42 | -31.5% |
| QLD1 | 14.67 | 10.70 | -27.1% |
| SA1 | 44.47 | 37.46 | -15.8% |
| TAS1 | 15.80 | 12.18 | -22.9% |
| VIC1 | 16.05 | 12.87 | -19.8% |
