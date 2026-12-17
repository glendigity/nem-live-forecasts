## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2351` (`v3`: 825 · `v4`: 1516 · `v5`: 10)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,167,144.33` vs AEMO Baseline `A$928,286.97` (**+238,857.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,149,682.63` vs AEMO Baseline `A$910,516.72` (**+239,165.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,118.62` vs AEMO Baseline `A$33,913.58` (**-4,794.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,151,348.62` (`277.3 MWh`) vs AEMO Baseline `A$946,429.43` (`521.3 MWh`) (**+204,919.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.68 | 11.43 | -31.5% |
| QLD1 | 14.70 | 10.72 | -27.1% |
| SA1 | 44.56 | 37.54 | -15.8% |
| TAS1 | 15.82 | 12.20 | -22.9% |
| VIC1 | 16.04 | 12.87 | -19.8% |
