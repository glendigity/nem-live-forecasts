## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3446` (`v3`: 825 · `v4`: 1516 · `v5`: 1105)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,490,498.88` vs AEMO Baseline `A$1,237,614.70` (**+252,884.18**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,465,284.74` vs AEMO Baseline `A$1,212,600.89` (**+252,683.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,593.82` vs AEMO Baseline `A$44,544.40` (**-5,950.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,487,378.77` (`390.5 MWh`) vs AEMO Baseline `A$1,241,086.57` (`416.3 MWh`) (**+246,292.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.60 | 10.56 | -27.7% |
| QLD1 | 12.64 | 9.33 | -26.2% |
| SA1 | 34.68 | 28.58 | -17.6% |
| TAS1 | 16.48 | 12.65 | -23.2% |
| VIC1 | 17.89 | 13.22 | -26.1% |
