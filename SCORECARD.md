## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2977` (`v3`: 825 · `v4`: 1516 · `v5`: 636)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,298,394.17` vs AEMO Baseline `A$1,055,162.12` (**+243,232.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,277,062.61` vs AEMO Baseline `A$1,033,730.39` (**+243,332.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,215.42` vs AEMO Baseline `A$38,346.20` (**-5,130.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,289,549.35` (`224.0 MWh`) vs AEMO Baseline `A$1,077,504.29` (`573.5 MWh`) (**+212,045.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.49 | 10.96 | -29.3% |
| QLD1 | 13.38 | 9.89 | -26.1% |
| SA1 | 37.23 | 31.39 | -15.7% |
| TAS1 | 14.69 | 11.68 | -20.5% |
| VIC1 | 15.20 | 12.37 | -18.6% |
