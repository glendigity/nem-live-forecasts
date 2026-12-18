## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2729` (`v3`: 825 · `v4`: 1516 · `v5`: 388)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,243,272.50` vs AEMO Baseline `A$1,019,777.26` (**+223,495.24**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,223,512.04` vs AEMO Baseline `A$999,799.86` (**+223,712.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,612.65` vs AEMO Baseline `A$36,614.43` (**-5,001.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,247,408.57` (`88.1 MWh`) vs AEMO Baseline `A$1,028,410.20` (`84.3 MWh`) (**+218,998.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.14 | 11.19 | -30.7% |
| QLD1 | 14.09 | 10.30 | -26.9% |
| SA1 | 39.91 | 33.54 | -16.0% |
| TAS1 | 15.18 | 11.90 | -21.6% |
| VIC1 | 15.57 | 12.58 | -19.2% |
