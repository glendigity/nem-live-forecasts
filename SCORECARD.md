## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2919` (`v3`: 825 · `v4`: 1516 · `v5`: 578)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,276,687.75` vs AEMO Baseline `A$1,037,650.76` (**+239,036.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,255,743.69` vs AEMO Baseline `A$1,016,502.37` (**+239,241.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,001.06` vs AEMO Baseline `A$37,978.54` (**-4,977.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,293,144.55` (`594.1 MWh`) vs AEMO Baseline `A$1,076,996.51` (`847.4 MWh`) (**+216,148.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.71 | 11.11 | -29.3% |
| QLD1 | 13.60 | 10.04 | -26.2% |
| SA1 | 37.85 | 31.90 | -15.7% |
| TAS1 | 14.84 | 11.79 | -20.6% |
| VIC1 | 15.18 | 12.41 | -18.2% |
