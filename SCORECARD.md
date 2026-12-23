## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4076` (`v3`: 825 · `v4`: 1516 · `v5`: 1735)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,852,638.75` vs AEMO Baseline `A$1,552,447.18` (**+300,191.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,822,108.08` vs AEMO Baseline `A$1,522,256.91` (**+299,851.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,161.65` vs AEMO Baseline `A$51,268.35` (**-6,106.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,853,496.65` (`492.9 MWh`) vs AEMO Baseline `A$1,563,758.13` (`422.1 MWh`) (**+289,738.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.52 | 9.93 | -26.5% |
| QLD1 | 11.62 | 8.65 | -25.5% |
| SA1 | 33.06 | 27.31 | -17.4% |
| TAS1 | 19.33 | 13.76 | -28.8% |
| VIC1 | 25.75 | 18.45 | -28.3% |
