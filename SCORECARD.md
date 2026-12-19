## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2998` (`v3`: 825 · `v4`: 1516 · `v5`: 657)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,308,801.71` vs AEMO Baseline `A$1,073,961.81` (**+234,839.89**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,287,248.90` vs AEMO Baseline `A$1,052,238.42` (**+235,010.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,328.46` vs AEMO Baseline `A$38,459.20` (**-5,130.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,298,232.17` (`50.9 MWh`) vs AEMO Baseline `A$1,078,561.93` (`257.2 MWh`) (**+219,670.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.45 | 10.92 | -29.3% |
| QLD1 | 13.33 | 9.85 | -26.1% |
| SA1 | 37.02 | 31.22 | -15.7% |
| TAS1 | 14.64 | 11.64 | -20.5% |
| VIC1 | 15.15 | 12.33 | -18.6% |
