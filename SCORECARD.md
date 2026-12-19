## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2961` (`v3`: 825 · `v4`: 1516 · `v5`: 620)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,297,137.06` vs AEMO Baseline `A$1,054,058.84` (**+243,078.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,275,842.17` vs AEMO Baseline `A$1,032,643.78` (**+243,198.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,084.16` vs AEMO Baseline `A$38,204.42` (**-5,120.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,289,525.05` (`247.0 MWh`) vs AEMO Baseline `A$1,077,779.38` (`591.6 MWh`) (**+211,745.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.56 | 11.00 | -29.3% |
| QLD1 | 13.44 | 9.93 | -26.1% |
| SA1 | 37.39 | 31.53 | -15.7% |
| TAS1 | 14.75 | 11.72 | -20.5% |
| VIC1 | 15.24 | 12.41 | -18.6% |
