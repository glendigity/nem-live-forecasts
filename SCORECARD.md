## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5585` (`v3`: 825 · `v4`: 1516 · `v5`: 3244)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,254,082.29` vs AEMO Baseline `A$1,873,763.80` (**+380,318.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,212,667.81` vs AEMO Baseline `A$1,834,799.91` (**+377,867.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$54,481.60` vs AEMO Baseline `A$62,067.47` (**-7,585.86**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,257,802.04` (`484.7 MWh`) vs AEMO Baseline `A$1,908,444.40` (`589.8 MWh`) (**+349,357.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.17 | 9.27 | -23.8% |
| QLD1 | 10.58 | 7.97 | -24.7% |
| SA1 | 27.78 | 22.44 | -19.2% |
| TAS1 | 19.41 | 13.49 | -30.5% |
| VIC1 | 23.28 | 16.83 | -27.7% |
