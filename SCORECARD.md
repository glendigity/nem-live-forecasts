## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4432` (`v3`: 825 · `v4`: 1516 · `v5`: 2091)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,902,029.97` vs AEMO Baseline `A$1,590,497.45` (**+311,532.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,869,300.24` vs AEMO Baseline `A$1,558,756.76` (**+310,543.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,987.22` vs AEMO Baseline `A$53,112.56` (**-6,125.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,916,704.65` (`524.5 MWh`) vs AEMO Baseline `A$1,611,882.16` (`415.2 MWh`) (**+304,822.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.16 | 9.78 | -25.7% |
| QLD1 | 11.31 | 8.42 | -25.6% |
| SA1 | 31.11 | 25.79 | -17.1% |
| TAS1 | 19.32 | 13.73 | -28.9% |
| VIC1 | 24.85 | 17.81 | -28.3% |
