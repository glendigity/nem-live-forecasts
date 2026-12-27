## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5020` (`v3`: 825 · `v4`: 1516 · `v5`: 2679)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,022,185.93` vs AEMO Baseline `A$1,675,307.65` (**+346,878.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,328.13` vs AEMO Baseline `A$1,640,339.61` (**+344,988.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,944.66` vs AEMO Baseline `A$56,391.88` (**-6,447.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,035,272.79` (`896.9 MWh`) vs AEMO Baseline `A$1,696,731.49` (`739.0 MWh`) (**+338,541.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.51 | 9.43 | -24.7% |
| QLD1 | 10.60 | 7.94 | -25.0% |
| SA1 | 28.23 | 23.41 | -17.1% |
| TAS1 | 19.18 | 13.28 | -30.8% |
| VIC1 | 22.84 | 16.43 | -28.1% |
