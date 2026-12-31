## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6066` (`v3`: 825 · `v4`: 1516 · `v5`: 3725)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,413,853.03` vs AEMO Baseline `A$2,022,816.79` (**+391,036.24**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,368,546.82` vs AEMO Baseline `A$1,980,536.08` (**+388,010.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,121.37` vs AEMO Baseline `A$69,932.50` (**-8,811.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,439,496.76` (`529.3 MWh`) vs AEMO Baseline `A$2,042,861.75` (`281.6 MWh`) (**+396,635.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.00 | 9.23 | -23.1% |
| QLD1 | 10.93 | 8.12 | -25.7% |
| SA1 | 26.75 | 21.63 | -19.2% |
| TAS1 | 19.78 | 13.66 | -30.9% |
| VIC1 | 23.03 | 16.55 | -28.2% |
