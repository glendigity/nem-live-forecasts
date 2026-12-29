## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5605` (`v3`: 825 · `v4`: 1516 · `v5`: 3264)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,294,615.05` vs AEMO Baseline `A$1,896,807.02` (**+397,808.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,252,725.56` vs AEMO Baseline `A$1,857,509.53` (**+395,216.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,471.55` vs AEMO Baseline `A$63,352.12` (**-7,880.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,291,041.36` (`471.2 MWh`) vs AEMO Baseline `A$1,919,053.96` (`613.1 MWh`) (**+371,987.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.22 | 9.31 | -23.8% |
| QLD1 | 10.72 | 8.00 | -25.3% |
| SA1 | 27.74 | 22.40 | -19.3% |
| TAS1 | 19.56 | 13.57 | -30.6% |
| VIC1 | 23.88 | 17.32 | -27.4% |
