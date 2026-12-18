## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2723` (`v3`: 825 · `v4`: 1516 · `v5`: 382)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,244,045.33` vs AEMO Baseline `A$1,020,160.59` (**+223,884.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,224,326.54` vs AEMO Baseline `A$1,000,199.86` (**+224,126.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,574.15` vs AEMO Baseline `A$36,563.76` (**-4,989.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,238,294.07` (`49.7 MWh`) vs AEMO Baseline `A$1,019,773.01` (`68.9 MWh`) (**+218,521.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.14 | 11.20 | -30.6% |
| QLD1 | 14.10 | 10.31 | -26.9% |
| SA1 | 39.97 | 33.59 | -15.9% |
| TAS1 | 15.20 | 11.92 | -21.6% |
| VIC1 | 15.58 | 12.60 | -19.1% |
