## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4732` (`v3`: 825 · `v4`: 1516 · `v5`: 2391)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,934,045.54` vs AEMO Baseline `A$1,613,016.67` (**+321,028.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,899,986.56` vs AEMO Baseline `A$1,580,232.84` (**+319,753.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,507.64` vs AEMO Baseline `A$54,678.41` (**-6,170.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,948,494.20` (`518.9 MWh`) vs AEMO Baseline `A$1,634,911.25` (`473.9 MWh`) (**+313,582.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.84 | 9.60 | -25.2% |
| QLD1 | 10.85 | 8.10 | -25.4% |
| SA1 | 29.46 | 24.45 | -17.0% |
| TAS1 | 19.57 | 13.55 | -30.8% |
| VIC1 | 23.81 | 17.08 | -28.3% |
