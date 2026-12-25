## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4660` (`v3`: 825 · `v4`: 1516 · `v5`: 2319)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,931,030.36` vs AEMO Baseline `A$1,610,016.85` (**+321,013.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,897,318.87` vs AEMO Baseline `A$1,577,408.02` (**+319,910.85**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,206.39` vs AEMO Baseline `A$54,333.17` (**-6,126.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,940,464.56` (`427.6 MWh`) vs AEMO Baseline `A$1,629,752.60` (`479.8 MWh`) (**+310,711.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.96 | 9.67 | -25.4% |
| QLD1 | 10.99 | 8.20 | -25.4% |
| SA1 | 29.83 | 24.76 | -17.0% |
| TAS1 | 19.25 | 13.56 | -29.6% |
| VIC1 | 24.08 | 17.25 | -28.4% |
