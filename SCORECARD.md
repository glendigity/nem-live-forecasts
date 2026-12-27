## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5088` (`v3`: 825 · `v4`: 1516 · `v5`: 2747)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,044,818.19` vs AEMO Baseline `A$1,691,148.77` (**+353,669.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,007,509.38` vs AEMO Baseline `A$1,655,668.92` (**+351,840.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,575.22` vs AEMO Baseline `A$57,109.92` (**-6,534.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,086,591.38` (`777.6 MWh`) vs AEMO Baseline `A$1,742,257.56` (`792.8 MWh`) (**+344,333.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.56 | 9.46 | -24.7% |
| QLD1 | 10.66 | 8.00 | -24.9% |
| SA1 | 28.01 | 23.25 | -17.0% |
| TAS1 | 19.07 | 13.24 | -30.6% |
| VIC1 | 22.68 | 16.36 | -27.9% |
