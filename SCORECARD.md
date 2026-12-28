## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5446` (`v3`: 825 · `v4`: 1516 · `v5`: 3105)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,496.50` vs AEMO Baseline `A$1,814,064.92` (**+376,431.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,586.42` vs AEMO Baseline `A$1,776,619.60` (**+373,966.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,233.25` vs AEMO Baseline `A$59,544.54` (**-7,311.29**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,174,290.67` (`81.8 MWh`) vs AEMO Baseline `A$1,812,840.24` (`118.7 MWh`) (**+361,450.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.28 | 9.32 | -24.1% |
| QLD1 | 10.48 | 7.92 | -24.4% |
| SA1 | 27.86 | 22.48 | -19.3% |
| TAS1 | 18.54 | 12.93 | -30.3% |
| VIC1 | 22.11 | 15.93 | -27.9% |
