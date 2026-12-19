## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2792` (`v3`: 825 · `v4`: 1516 · `v5`: 451)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,258,800.54` vs AEMO Baseline `A$1,035,757.81` (**+223,042.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,238,681.75` vs AEMO Baseline `A$1,015,339.36` (**+223,342.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,158.40` vs AEMO Baseline `A$37,068.42` (**-4,910.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,260,438.35` (`268.0 MWh`) vs AEMO Baseline `A$1,041,723.24` (`274.8 MWh`) (**+218,715.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.06 | 11.26 | -29.9% |
| QLD1 | 13.95 | 10.22 | -26.7% |
| SA1 | 39.20 | 33.03 | -15.7% |
| TAS1 | 15.09 | 11.97 | -20.7% |
| VIC1 | 15.45 | 12.64 | -18.2% |
