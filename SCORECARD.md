## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4584` (`v3`: 825 · `v4`: 1516 · `v5`: 2243)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,907,968.69` vs AEMO Baseline `A$1,599,764.32` (**+308,204.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,874,756.60` vs AEMO Baseline `A$1,567,555.50` (**+307,201.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,989.35` vs AEMO Baseline `A$54,115.75` (**-6,126.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,936,302.82` (`868.9 MWh`) vs AEMO Baseline `A$1,628,785.44` (`763.1 MWh`) (**+307,517.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.07 | 9.76 | -25.3% |
| QLD1 | 11.07 | 8.26 | -25.4% |
| SA1 | 30.27 | 25.12 | -17.0% |
| TAS1 | 19.25 | 13.68 | -28.9% |
| VIC1 | 24.46 | 17.52 | -28.4% |
