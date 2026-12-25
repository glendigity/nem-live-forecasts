## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4665` (`v3`: 825 · `v4`: 1516 · `v5`: 2324)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,931,084.79` vs AEMO Baseline `A$1,610,082.03` (**+321,002.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,897,356.64` vs AEMO Baseline `A$1,577,464.88` (**+319,891.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,224.48` vs AEMO Baseline `A$54,351.59` (**-6,127.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,945,405.76` (`426.2 MWh`) vs AEMO Baseline `A$1,631,757.34` (`470.7 MWh`) (**+313,648.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.96 | 9.67 | -25.4% |
| QLD1 | 10.99 | 8.19 | -25.4% |
| SA1 | 29.81 | 24.74 | -17.0% |
| TAS1 | 19.26 | 13.56 | -29.6% |
| VIC1 | 24.05 | 17.24 | -28.3% |
