## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4985` (`v3`: 825 · `v4`: 1516 · `v5`: 2644)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,021,842.97` vs AEMO Baseline `A$1,677,648.52` (**+344,194.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,521.26` vs AEMO Baseline `A$1,643,179.01` (**+342,342.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,622.29` vs AEMO Baseline `A$56,062.92` (**-6,440.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,035,143.55` (`486.3 MWh`) vs AEMO Baseline `A$1,699,241.93` (`329.5 MWh`) (**+335,901.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.55 | 9.43 | -24.8% |
| QLD1 | 10.63 | 7.95 | -25.2% |
| SA1 | 28.39 | 23.54 | -17.1% |
| TAS1 | 19.23 | 13.25 | -31.1% |
| VIC1 | 22.96 | 16.51 | -28.1% |
