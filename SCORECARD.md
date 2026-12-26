## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4723` (`v3`: 825 · `v4`: 1516 · `v5`: 2382)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,933,740.59` vs AEMO Baseline `A$1,612,834.30` (**+320,906.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,899,723.28` vs AEMO Baseline `A$1,580,067.14` (**+319,656.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,438.29` vs AEMO Baseline `A$54,587.89` (**-6,149.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,948,165.31` (`480.4 MWh`) vs AEMO Baseline `A$1,634,660.78` (`458.5 MWh`) (**+313,504.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.86 | 9.62 | -25.2% |
| QLD1 | 10.87 | 8.11 | -25.4% |
| SA1 | 29.51 | 24.49 | -17.0% |
| TAS1 | 19.53 | 13.56 | -30.6% |
| VIC1 | 23.85 | 17.11 | -28.3% |
