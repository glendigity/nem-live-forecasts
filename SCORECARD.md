## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5055` (`v3`: 825 · `v4`: 1516 · `v5`: 2714)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,028,383.65` vs AEMO Baseline `A$1,683,651.89` (**+344,731.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,991,233.17` vs AEMO Baseline `A$1,648,255.38` (**+342,977.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,481.32` vs AEMO Baseline `A$56,956.49` (**-6,475.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,088,700.41` (`949.4 MWh`) vs AEMO Baseline `A$1,743,427.81` (`866.4 MWh`) (**+345,272.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.58 | 9.47 | -24.7% |
| QLD1 | 10.67 | 8.00 | -25.0% |
| SA1 | 28.12 | 23.35 | -17.0% |
| TAS1 | 19.15 | 13.29 | -30.6% |
| VIC1 | 22.77 | 16.42 | -27.9% |
