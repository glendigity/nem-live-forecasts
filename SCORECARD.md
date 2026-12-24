## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4409` (`v3`: 825 · `v4`: 1516 · `v5`: 2068)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,892,414.89` vs AEMO Baseline `A$1,584,030.20` (**+308,384.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,859,876.82` vs AEMO Baseline `A$1,552,397.85` (**+307,478.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,788.50` vs AEMO Baseline `A$52,913.19` (**-6,124.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,906,695.63` (`347.8 MWh`) vs AEMO Baseline `A$1,605,268.73` (`315.3 MWh`) (**+301,426.90**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.18 | 9.76 | -25.9% |
| QLD1 | 11.36 | 8.45 | -25.6% |
| SA1 | 31.23 | 25.87 | -17.2% |
| TAS1 | 19.17 | 13.65 | -28.8% |
| VIC1 | 24.69 | 17.75 | -28.1% |
