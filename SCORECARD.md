## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4612` (`v3`: 825 · `v4`: 1516 · `v5`: 2271)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,910,193.36` vs AEMO Baseline `A$1,601,167.84` (**+309,025.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,876,947.94` vs AEMO Baseline `A$1,568,917.35` (**+308,030.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,068.66` vs AEMO Baseline `A$54,195.04` (**-6,126.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,942,206.19` (`832.7 MWh`) vs AEMO Baseline `A$1,632,010.04` (`718.0 MWh`) (**+310,196.16**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.01 | 9.72 | -25.3% |
| QLD1 | 11.02 | 8.22 | -25.4% |
| SA1 | 30.10 | 24.99 | -17.0% |
| TAS1 | 19.20 | 13.64 | -29.0% |
| VIC1 | 24.32 | 17.42 | -28.4% |
