## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5509` (`v3`: 825 · `v4`: 1516 · `v5`: 3168)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,197,234.41` vs AEMO Baseline `A$1,823,652.87` (**+373,581.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,156,922.38` vs AEMO Baseline `A$1,785,885.82` (**+371,036.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,560.91` vs AEMO Baseline `A$59,980.79` (**-7,419.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,225,205.52` (`371.3 MWh`) vs AEMO Baseline `A$1,858,846.17` (`241.4 MWh`) (**+366,359.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.22 | 9.28 | -24.0% |
| QLD1 | 10.42 | 7.89 | -24.4% |
| SA1 | 27.99 | 22.62 | -19.2% |
| TAS1 | 19.00 | 13.11 | -31.0% |
| VIC1 | 22.12 | 15.91 | -28.1% |
