## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5936` (`v3`: 825 · `v4`: 1516 · `v5`: 3595)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,382,264.51` vs AEMO Baseline `A$1,967,902.02` (**+414,362.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,337,951.81` vs AEMO Baseline `A$1,926,572.60` (**+411,379.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,567.20` vs AEMO Baseline `A$68,311.28` (**-8,744.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,134.57` (`501.7 MWh`) vs AEMO Baseline `A$2,005,147.53` (`594.3 MWh`) (**+392,987.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.31 | -23.1% |
| QLD1 | 11.05 | 8.21 | -25.7% |
| SA1 | 26.97 | 21.81 | -19.1% |
| TAS1 | 19.91 | 13.67 | -31.4% |
| VIC1 | 23.29 | 16.73 | -28.2% |
