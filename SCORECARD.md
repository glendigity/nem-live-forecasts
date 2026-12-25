## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4654` (`v3`: 825 · `v4`: 1516 · `v5`: 2313)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,929,355.74` vs AEMO Baseline `A$1,609,481.33` (**+319,874.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,895,710.32` vs AEMO Baseline `A$1,576,914.18` (**+318,796.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,189.67` vs AEMO Baseline `A$54,316.35` (**-6,126.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,935,443.64` (`499.2 MWh`) vs AEMO Baseline `A$1,627,822.05` (`525.0 MWh`) (**+307,621.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.96 | 9.68 | -25.3% |
| QLD1 | 10.99 | 8.20 | -25.4% |
| SA1 | 29.87 | 24.79 | -17.0% |
| TAS1 | 19.23 | 13.56 | -29.5% |
| VIC1 | 24.11 | 17.27 | -28.4% |
