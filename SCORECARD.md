## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6203` (`v3`: 825 · `v4`: 1516 · `v5`: 3862)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,459,428.56` vs AEMO Baseline `A$2,043,489.53` (**+415,939.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,413,308.32` vs AEMO Baseline `A$2,000,262.66` (**+413,045.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,829.76` vs AEMO Baseline `A$70,687.58` (**-8,857.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,504,760.58` (`845.0 MWh`) vs AEMO Baseline `A$2,101,647.31` (`852.9 MWh`) (**+403,113.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.89 | 9.20 | -22.7% |
| QLD1 | 10.92 | 8.13 | -25.5% |
| SA1 | 26.58 | 21.61 | -18.7% |
| TAS1 | 19.51 | 13.57 | -30.5% |
| VIC1 | 22.68 | 16.30 | -28.1% |
