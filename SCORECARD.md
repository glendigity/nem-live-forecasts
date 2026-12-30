## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5798` (`v3`: 825 · `v4`: 1516 · `v5`: 3457)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,429.70` vs AEMO Baseline `A$1,943,876.18` (**+391,553.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,473.31` vs AEMO Baseline `A$1,903,636.06` (**+388,837.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$57,499.75` vs AEMO Baseline `A$66,108.58` (**-8,608.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,339,260.73` (`258.8 MWh`) vs AEMO Baseline `A$1,956,404.75` (`233.0 MWh`) (**+382,855.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.05 | 9.25 | -23.3% |
| QLD1 | 10.72 | 8.04 | -25.0% |
| SA1 | 27.42 | 22.17 | -19.2% |
| TAS1 | 20.04 | 13.72 | -31.6% |
| VIC1 | 23.63 | 16.98 | -28.1% |
