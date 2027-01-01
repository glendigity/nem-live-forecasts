## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6336` (`v3`: 825 · `v4`: 1516 · `v5`: 3995)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,534,508.27` vs AEMO Baseline `A$2,092,161.90` (**+442,346.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,487,132.34` vs AEMO Baseline `A$2,048,044.84` (**+439,087.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,202.45` vs AEMO Baseline `A$72,081.91` (**-8,879.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,550,334.80` (`565.0 MWh`) vs AEMO Baseline `A$2,120,126.75` (`536.5 MWh`) (**+430,208.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.80 | 9.12 | -22.7% |
| QLD1 | 10.81 | 8.04 | -25.6% |
| SA1 | 26.52 | 21.43 | -19.2% |
| TAS1 | 19.32 | 13.50 | -30.1% |
| VIC1 | 22.37 | 16.08 | -28.1% |
