## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2913` (`v3`: 825 · `v4`: 1516 · `v5`: 572)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,276,304.33` vs AEMO Baseline `A$1,037,267.35` (**+239,036.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,255,368.61` vs AEMO Baseline `A$1,016,127.29` (**+239,241.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,979.81` vs AEMO Baseline `A$37,957.84` (**-4,978.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,292,897.74` (`603.1 MWh`) vs AEMO Baseline `A$1,077,068.00` (`856.5 MWh`) (**+215,829.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.73 | 11.13 | -29.2% |
| QLD1 | 13.62 | 10.06 | -26.2% |
| SA1 | 37.92 | 31.96 | -15.7% |
| TAS1 | 14.85 | 11.80 | -20.5% |
| VIC1 | 15.18 | 12.42 | -18.2% |
