## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3624` (`v3`: 825 · `v4`: 1516 · `v5`: 1283)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,523,411.59` vs AEMO Baseline `A$1,272,983.29` (**+250,428.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,496,998.68` vs AEMO Baseline `A$1,246,685.09` (**+250,313.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,366.14` vs AEMO Baseline `A$45,330.54` (**-5,964.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,539,658.40` (`444.7 MWh`) vs AEMO Baseline `A$1,282,200.41` (`277.3 MWh`) (**+257,457.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.25 | 10.26 | -28.0% |
| QLD1 | 12.19 | 9.03 | -25.9% |
| SA1 | 33.47 | 27.53 | -17.7% |
| TAS1 | 16.61 | 12.76 | -23.2% |
| VIC1 | 18.53 | 13.35 | -27.9% |
