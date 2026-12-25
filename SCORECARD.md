## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4539` (`v3`: 825 · `v4`: 1516 · `v5`: 2198)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,915.77` vs AEMO Baseline `A$1,598,187.32` (**+307,728.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,745.34` vs AEMO Baseline `A$1,566,003.50` (**+306,741.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,847.84` vs AEMO Baseline `A$53,974.19` (**-6,126.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,934,772.82` (`914.1 MWh`) vs AEMO Baseline `A$1,627,095.87` (`790.3 MWh`) (**+307,676.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.83 | -25.2% |
| QLD1 | 11.14 | 8.31 | -25.4% |
| SA1 | 30.54 | 25.34 | -17.0% |
| TAS1 | 19.40 | 13.75 | -29.1% |
| VIC1 | 24.70 | 17.68 | -28.4% |
