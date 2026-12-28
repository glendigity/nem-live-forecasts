## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5339` (`v3`: 825 · `v4`: 1516 · `v5`: 2998)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,114,675.33` vs AEMO Baseline `A$1,744,390.00` (**+370,285.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,075,611.53` vs AEMO Baseline `A$1,707,633.69` (**+367,977.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,988.75` vs AEMO Baseline `A$59,130.50` (**-7,141.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,146,721.33` (`598.4 MWh`) vs AEMO Baseline `A$1,781,121.12` (`615.2 MWh`) (**+365,600.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.35 | 9.38 | -24.0% |
| QLD1 | 10.51 | 7.92 | -24.7% |
| SA1 | 28.18 | 22.73 | -19.3% |
| TAS1 | 18.64 | 12.98 | -30.3% |
| VIC1 | 22.15 | 15.95 | -28.0% |
