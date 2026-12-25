## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4534` (`v3`: 825 · `v4`: 1516 · `v5`: 2193)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,999.02` vs AEMO Baseline `A$1,598,270.57` (**+307,728.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,836.92` vs AEMO Baseline `A$1,566,095.09` (**+306,741.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,829.81` vs AEMO Baseline `A$53,956.11` (**-6,126.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,933,349.12` (`923.1 MWh`) vs AEMO Baseline `A$1,626,314.74` (`799.3 MWh`) (**+307,034.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.83 | -25.2% |
| QLD1 | 11.15 | 8.32 | -25.4% |
| SA1 | 30.56 | 25.37 | -17.0% |
| TAS1 | 19.42 | 13.76 | -29.1% |
| VIC1 | 24.72 | 17.70 | -28.4% |
