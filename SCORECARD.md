## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3253` (`v3`: 825 · `v4`: 1516 · `v5`: 912)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,364,024.63` vs AEMO Baseline `A$1,105,146.64` (**+258,877.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,340,854.04` vs AEMO Baseline `A$1,082,062.42` (**+258,791.62**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,661.06` vs AEMO Baseline `A$42,434.10` (**-5,773.05**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,027.47` (`391.9 MWh`) vs AEMO Baseline `A$1,131,750.21` (`575.4 MWh`) (**+235,277.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.84 | 10.60 | -28.6% |
| QLD1 | 12.74 | 9.48 | -25.6% |
| SA1 | 34.90 | 29.36 | -15.9% |
| TAS1 | 14.95 | 11.66 | -22.0% |
| VIC1 | 15.95 | 12.28 | -23.0% |
