## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3470` (`v3`: 825 · `v4`: 1516 · `v5`: 1129)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,495,830.27` vs AEMO Baseline `A$1,239,071.68` (**+256,758.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,470,549.85` vs AEMO Baseline `A$1,214,025.79` (**+256,524.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,644.03` vs AEMO Baseline `A$44,635.08` (**-5,991.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,498,903.91` (`335.4 MWh`) vs AEMO Baseline `A$1,252,505.04` (`398.2 MWh`) (**+246,398.87**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.57 | 10.52 | -27.8% |
| QLD1 | 12.57 | 9.29 | -26.1% |
| SA1 | 34.51 | 28.45 | -17.6% |
| TAS1 | 16.38 | 12.59 | -23.2% |
| VIC1 | 17.80 | 13.17 | -26.0% |
