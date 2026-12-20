## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3230` (`v3`: 825 · `v4`: 1516 · `v5`: 889)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,362,714.86` vs AEMO Baseline `A$1,104,492.05` (**+258,222.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,339,577.60` vs AEMO Baseline `A$1,081,416.17` (**+258,161.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,421.44` vs AEMO Baseline `A$42,122.57` (**-5,701.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,368,208.80` (`411.3 MWh`) vs AEMO Baseline `A$1,130,716.19` (`584.4 MWh`) (**+237,492.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.91 | 10.64 | -28.6% |
| QLD1 | 12.81 | 9.53 | -25.6% |
| SA1 | 35.11 | 29.53 | -15.9% |
| TAS1 | 15.02 | 11.72 | -22.0% |
| VIC1 | 16.03 | 12.35 | -22.9% |
