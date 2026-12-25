## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4525` (`v3`: 825 · `v4`: 1516 · `v5`: 2184)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,612.23` vs AEMO Baseline `A$1,597,817.13` (**+307,795.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,516.81` vs AEMO Baseline `A$1,565,716.64` (**+306,800.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,804.11` vs AEMO Baseline `A$53,930.44` (**-6,126.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,931,333.83` (`861.7 MWh`) vs AEMO Baseline `A$1,624,452.15` (`730.2 MWh`) (**+306,881.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.17 | 9.84 | -25.2% |
| QLD1 | 11.16 | 8.33 | -25.4% |
| SA1 | 30.62 | 25.41 | -17.0% |
| TAS1 | 19.45 | 13.78 | -29.2% |
| VIC1 | 24.77 | 17.73 | -28.4% |
