## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2560` (`v3`: 825 · `v4`: 1516 · `v5`: 219)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,196,841.94` vs AEMO Baseline `A$976,203.66` (**+220,638.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,178,057.51` vs AEMO Baseline `A$957,103.15` (**+220,954.36**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,993.64` vs AEMO Baseline `A$35,826.10` (**-4,832.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,200,596.65` (`531.5 MWh`) vs AEMO Baseline `A$979,853.32` (`567.2 MWh`) (**+220,743.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.41 | 11.42 | -30.4% |
| QLD1 | 14.57 | 10.63 | -27.0% |
| SA1 | 41.82 | 35.24 | -15.7% |
| TAS1 | 15.55 | 12.14 | -21.9% |
| VIC1 | 15.57 | 12.63 | -18.9% |
