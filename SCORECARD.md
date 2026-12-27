## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5094` (`v3`: 825 · `v4`: 1516 · `v5`: 2753)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,046,440.30` vs AEMO Baseline `A$1,691,148.77` (**+355,291.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,009,114.82` vs AEMO Baseline `A$1,655,668.92` (**+353,445.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,590.79` vs AEMO Baseline `A$57,125.71` (**-6,534.91**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,583.05` (`759.6 MWh`) vs AEMO Baseline `A$1,743,529.96` (`792.8 MWh`) (**+344,053.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.55 | 9.46 | -24.7% |
| QLD1 | 10.65 | 7.99 | -24.9% |
| SA1 | 27.98 | 23.23 | -17.0% |
| TAS1 | 19.05 | 13.23 | -30.6% |
| VIC1 | 22.66 | 16.35 | -27.9% |
