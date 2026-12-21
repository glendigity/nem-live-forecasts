## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3590` (`v3`: 825 · `v4`: 1516 · `v5`: 1249)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,511,612.58` vs AEMO Baseline `A$1,264,336.36` (**+247,276.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,485,478.00` vs AEMO Baseline `A$1,238,324.83` (**+247,153.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,157.82` vs AEMO Baseline `A$45,116.49` (**-5,958.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,526,812.30` (`512.5 MWh`) vs AEMO Baseline `A$1,275,303.62` (`320.7 MWh`) (**+251,508.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.34 | 10.30 | -28.2% |
| QLD1 | 12.27 | 9.09 | -25.9% |
| SA1 | 33.65 | 27.72 | -17.6% |
| TAS1 | 16.41 | 12.62 | -23.1% |
| VIC1 | 18.09 | 13.21 | -27.0% |
