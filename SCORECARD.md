## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3066` (`v3`: 825 · `v4`: 1516 · `v5`: 725)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,518.52` vs AEMO Baseline `A$1,075,927.26` (**+227,591.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,582.57` vs AEMO Baseline `A$1,053,837.20` (**+227,745.37**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,777.05` vs AEMO Baseline `A$38,938.60` (**-5,161.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,746.94` (`320.9 MWh`) vs AEMO Baseline `A$1,089,933.32` (`361.1 MWh`) (**+228,813.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.28 | 10.88 | -28.8% |
| QLD1 | 13.19 | 9.77 | -25.9% |
| SA1 | 36.26 | 30.63 | -15.5% |
| TAS1 | 14.61 | 11.50 | -21.3% |
| VIC1 | 15.14 | 12.21 | -19.3% |
