## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5215` (`v3`: 825 · `v4`: 1516 · `v5`: 2874)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,123,581.45` vs AEMO Baseline `A$1,743,380.41` (**+380,201.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,432.60` vs AEMO Baseline `A$1,707,308.90` (**+378,123.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,104.10` vs AEMO Baseline `A$58,233.52` (**-7,129.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,127,679.10` (`117.3 MWh`) vs AEMO Baseline `A$1,760,945.93` (`368.4 MWh`) (**+366,733.17**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.49 | 9.41 | -24.7% |
| QLD1 | 10.56 | 7.93 | -24.9% |
| SA1 | 27.69 | 22.89 | -17.3% |
| TAS1 | 18.87 | 13.11 | -30.5% |
| VIC1 | 22.47 | 16.15 | -28.1% |
