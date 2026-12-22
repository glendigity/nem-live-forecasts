## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3726` (`v3`: 825 · `v4`: 1516 · `v5`: 1385)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,800,996.34` vs AEMO Baseline `A$1,499,735.87` (**+301,260.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,772,540.44` vs AEMO Baseline `A$1,471,513.39` (**+301,027.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,783.20` vs AEMO Baseline `A$48,800.17` (**-6,016.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,794,799.85` (`356.0 MWh`) vs AEMO Baseline `A$1,516,424.86` (`496.3 MWh`) (**+278,374.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.03 | 10.17 | -27.5% |
| QLD1 | 12.01 | 8.91 | -25.8% |
| SA1 | 35.54 | 29.25 | -17.7% |
| TAS1 | 18.06 | 14.10 | -21.9% |
| VIC1 | 27.68 | 19.66 | -29.0% |
