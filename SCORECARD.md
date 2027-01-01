## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6372` (`v3`: 825 · `v4`: 1516 · `v5`: 4031)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,545,355.75` vs AEMO Baseline `A$2,097,871.36` (**+447,484.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,497,585.21` vs AEMO Baseline `A$2,053,482.25` (**+444,102.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,554.40` vs AEMO Baseline `A$72,361.22` (**-8,806.82**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,561,139.62` (`895.4 MWh`) vs AEMO Baseline `A$2,125,843.47` (`753.9 MWh`) (**+435,296.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.75 | 9.10 | -22.6% |
| QLD1 | 10.76 | 8.02 | -25.5% |
| SA1 | 26.61 | 21.54 | -19.1% |
| TAS1 | 19.33 | 13.51 | -30.1% |
| VIC1 | 22.52 | 16.06 | -28.7% |
