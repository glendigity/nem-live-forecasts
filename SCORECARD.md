## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5871` (`v3`: 825 · `v4`: 1516 · `v5`: 3530)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,341,953.51` vs AEMO Baseline `A$1,951,032.01` (**+390,921.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,298,036.29` vs AEMO Baseline `A$1,909,956.33` (**+388,079.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,410.72` vs AEMO Baseline `A$67,023.38` (**-8,612.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,358,560.94` (`826.9 MWh`) vs AEMO Baseline `A$1,965,550.50` (`719.1 MWh`) (**+393,010.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.14 | 9.35 | -23.0% |
| QLD1 | 10.94 | 8.12 | -25.8% |
| SA1 | 27.11 | 21.93 | -19.1% |
| TAS1 | 20.00 | 13.72 | -31.4% |
| VIC1 | 23.44 | 16.83 | -28.2% |
