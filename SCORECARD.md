## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2967` (`v3`: 825 · `v4`: 1516 · `v5`: 626)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,298,173.20` vs AEMO Baseline `A$1,055,162.12` (**+243,011.08**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,276,844.98` vs AEMO Baseline `A$1,033,730.39` (**+243,114.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,129.07` vs AEMO Baseline `A$38,253.03` (**-5,123.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,289,456.06` (`227.6 MWh`) vs AEMO Baseline `A$1,077,508.55` (`573.5 MWh`) (**+211,947.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.53 | 10.99 | -29.2% |
| QLD1 | 13.42 | 9.92 | -26.1% |
| SA1 | 37.34 | 31.48 | -15.7% |
| TAS1 | 14.73 | 11.71 | -20.5% |
| VIC1 | 15.23 | 12.40 | -18.6% |
