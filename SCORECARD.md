## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4209` (`v3`: 825 · `v4`: 1516 · `v5`: 1868)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,860,535.24` vs AEMO Baseline `A$1,569,466.48` (**+291,068.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,829,102.34` vs AEMO Baseline `A$1,538,825.79` (**+290,276.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,950.47` vs AEMO Baseline `A$52,089.02` (**-6,138.55**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,883,425.29` (`733.5 MWh`) vs AEMO Baseline `A$1,584,895.76` (`385.1 MWh`) (**+298,529.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.47 | 9.94 | -26.2% |
| QLD1 | 11.56 | 8.60 | -25.6% |
| SA1 | 32.47 | 26.87 | -17.2% |
| TAS1 | 19.40 | 13.70 | -29.4% |
| VIC1 | 25.20 | 18.08 | -28.2% |
