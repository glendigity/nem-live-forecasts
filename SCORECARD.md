## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5221` (`v3`: 825 · `v4`: 1516 · `v5`: 2880)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,124,252.65` vs AEMO Baseline `A$1,744,360.36` (**+379,892.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,998.17` vs AEMO Baseline `A$1,708,222.19` (**+377,775.98**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,117.26` vs AEMO Baseline `A$58,246.73` (**-7,129.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,125,068.42` (`170.0 MWh`) vs AEMO Baseline `A$1,760,191.43` (`363.0 MWh`) (**+364,876.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.47 | 9.40 | -24.7% |
| QLD1 | 10.55 | 7.93 | -24.9% |
| SA1 | 27.67 | 22.87 | -17.3% |
| TAS1 | 18.86 | 13.10 | -30.5% |
| VIC1 | 22.45 | 16.14 | -28.1% |
