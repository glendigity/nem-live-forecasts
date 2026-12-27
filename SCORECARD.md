## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5112` (`v3`: 825 · `v4`: 1516 · `v5`: 2771)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,047,997.96` vs AEMO Baseline `A$1,691,913.93` (**+356,084.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,010,655.82` vs AEMO Baseline `A$1,656,425.75` (**+354,230.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,641.46` vs AEMO Baseline `A$57,176.76` (**-6,535.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,086,207.30` (`741.5 MWh`) vs AEMO Baseline `A$1,742,182.00` (`783.7 MWh`) (**+344,025.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.54 | 9.44 | -24.7% |
| QLD1 | 10.64 | 7.98 | -25.0% |
| SA1 | 27.92 | 23.17 | -17.0% |
| TAS1 | 19.01 | 13.19 | -30.6% |
| VIC1 | 22.62 | 16.31 | -27.9% |
