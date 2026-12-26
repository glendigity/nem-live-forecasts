## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4844` (`v3`: 825 · `v4`: 1516 · `v5`: 2503)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,953,166.57` vs AEMO Baseline `A$1,622,083.90` (**+331,082.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,918,192.39` vs AEMO Baseline `A$1,588,544.19` (**+329,648.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,163.30` vs AEMO Baseline `A$55,375.97` (**-6,212.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,995,758.95` (`777.4 MWh`) vs AEMO Baseline `A$1,674,152.26` (`802.9 MWh`) (**+321,606.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.75 | 9.55 | -25.1% |
| QLD1 | 10.78 | 8.06 | -25.2% |
| SA1 | 28.96 | 24.05 | -16.9% |
| TAS1 | 19.60 | 13.46 | -31.3% |
| VIC1 | 23.44 | 16.82 | -28.2% |
