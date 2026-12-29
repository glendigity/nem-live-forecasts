## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5538` (`v3`: 825 · `v4`: 1516 · `v5`: 3197)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,212,365.75` vs AEMO Baseline `A$1,840,329.44` (**+372,036.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,171,817.44` vs AEMO Baseline `A$1,802,288.36` (**+369,529.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$53,426.35` vs AEMO Baseline `A$60,979.44` (**-7,553.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,218,591.82` (`355.0 MWh`) vs AEMO Baseline `A$1,851,099.26` (`243.2 MWh`) (**+367,492.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.19 | 9.27 | -24.0% |
| QLD1 | 10.41 | 7.87 | -24.4% |
| SA1 | 27.88 | 22.52 | -19.2% |
| TAS1 | 19.18 | 13.25 | -30.9% |
| VIC1 | 22.56 | 16.18 | -28.3% |
