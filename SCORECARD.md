## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2607` (`v3`: 825 · `v4`: 1516 · `v5`: 266)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,210,341.29` vs AEMO Baseline `A$972,323.18` (**+238,018.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,191,200.22` vs AEMO Baseline `A$952,981.00` (**+238,219.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,278.61` vs AEMO Baseline `A$36,178.21` (**-4,899.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,213,597.97` (`525.8 MWh`) vs AEMO Baseline `A$993,796.01` (`673.0 MWh`) (**+219,801.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.40 | 11.45 | -30.2% |
| QLD1 | 14.55 | 10.59 | -27.2% |
| SA1 | 41.18 | 34.68 | -15.8% |
| TAS1 | 15.51 | 12.09 | -22.0% |
| VIC1 | 15.48 | 12.55 | -18.9% |
