## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3692` (`v3`: 825 · `v4`: 1516 · `v5`: 1351)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,681,042.04` vs AEMO Baseline `A$1,405,516.78` (**+275,525.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,653,352.81` vs AEMO Baseline `A$1,377,869.29` (**+275,483.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,082.29` vs AEMO Baseline `A$48,063.36` (**-5,981.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,725,128.09` (`819.6 MWh`) vs AEMO Baseline `A$1,441,956.25` (`685.2 MWh`) (**+283,171.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.11 | 10.23 | -27.5% |
| QLD1 | 12.06 | 8.97 | -25.6% |
| SA1 | 35.28 | 29.09 | -17.5% |
| TAS1 | 17.83 | 13.81 | -22.5% |
| VIC1 | 24.00 | 17.39 | -27.5% |
