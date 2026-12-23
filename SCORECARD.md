## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4047` (`v3`: 825 · `v4`: 1516 · `v5`: 1706)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,841,590.97` vs AEMO Baseline `A$1,545,327.30` (**+296,263.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,811,221.57` vs AEMO Baseline `A$1,515,220.36` (**+296,001.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,051.10` vs AEMO Baseline `A$51,156.83` (**-6,105.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,856,731.12` (`628.5 MWh`) vs AEMO Baseline `A$1,565,618.60` (`512.5 MWh`) (**+291,112.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.59 | 9.99 | -26.5% |
| QLD1 | 11.67 | 8.69 | -25.5% |
| SA1 | 33.26 | 27.47 | -17.4% |
| TAS1 | 19.06 | 13.78 | -27.7% |
| VIC1 | 25.92 | 18.57 | -28.4% |
