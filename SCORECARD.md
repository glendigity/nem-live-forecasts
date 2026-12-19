## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2949` (`v3`: 825 · `v4`: 1516 · `v5`: 608)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,294,316.10` vs AEMO Baseline `A$1,053,506.37` (**+240,809.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,273,080.80` vs AEMO Baseline `A$1,032,099.64` (**+240,981.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,042.06` vs AEMO Baseline `A$38,123.34` (**-5,081.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,291,948.76` (`294.9 MWh`) vs AEMO Baseline `A$1,077,069.46` (`600.7 MWh`) (**+214,879.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.61 | 11.03 | -29.3% |
| QLD1 | 13.48 | 9.96 | -26.1% |
| SA1 | 37.52 | 31.63 | -15.7% |
| TAS1 | 14.78 | 11.74 | -20.5% |
| VIC1 | 15.24 | 12.42 | -18.5% |
