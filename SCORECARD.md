## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4596` (`v3`: 825 · `v4`: 1516 · `v5`: 2255)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,907,968.69` vs AEMO Baseline `A$1,599,680.99` (**+308,287.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,874,756.60` vs AEMO Baseline `A$1,567,463.84` (**+307,292.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,025.86` vs AEMO Baseline `A$54,152.26` (**-6,126.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,936,602.43` (`868.9 MWh`) vs AEMO Baseline `A$1,628,926.78` (`754.1 MWh`) (**+307,675.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.04 | 9.74 | -25.3% |
| QLD1 | 11.04 | 8.24 | -25.4% |
| SA1 | 30.20 | 25.06 | -17.0% |
| TAS1 | 19.20 | 13.64 | -28.9% |
| VIC1 | 24.40 | 17.47 | -28.4% |
