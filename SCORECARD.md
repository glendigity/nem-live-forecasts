## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2422` (`v3`: 825 · `v4`: 1516 · `v5`: 81)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,697.92` vs AEMO Baseline `A$946,679.58` (**+231,018.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,905.38` vs AEMO Baseline `A$928,609.34` (**+231,296.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,742.30` vs AEMO Baseline `A$34,572.76` (**-4,830.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,163,357.18` (`186.0 MWh`) vs AEMO Baseline `A$950,277.57` (`396.6 MWh`) (**+213,079.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.64 | 11.39 | -31.5% |
| QLD1 | 14.55 | 10.68 | -26.6% |
| SA1 | 43.61 | 36.69 | -15.9% |
| TAS1 | 15.71 | 12.12 | -22.9% |
| VIC1 | 15.96 | 12.84 | -19.5% |
