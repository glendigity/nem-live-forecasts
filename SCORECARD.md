## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5713` (`v3`: 825 · `v4`: 1516 · `v5`: 3372)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,337,272.47` vs AEMO Baseline `A$1,943,959.75` (**+393,312.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,294,584.04` vs AEMO Baseline `A$1,903,866.94` (**+390,717.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,291.44` vs AEMO Baseline `A$64,830.60` (**-8,539.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,324,217.40` (`273.0 MWh`) vs AEMO Baseline `A$1,943,820.64` (`292.4 MWh`) (**+380,396.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.14 | 9.27 | -23.7% |
| QLD1 | 10.79 | 8.10 | -25.0% |
| SA1 | 27.43 | 22.16 | -19.2% |
| TAS1 | 19.93 | 13.73 | -31.1% |
| VIC1 | 23.91 | 17.17 | -28.2% |
