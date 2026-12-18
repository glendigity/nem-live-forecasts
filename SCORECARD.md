## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2712` (`v3`: 825 · `v4`: 1516 · `v5`: 371)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,243,789.51` vs AEMO Baseline `A$1,020,533.37` (**+223,256.13**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,224,087.38` vs AEMO Baseline `A$1,000,605.98` (**+223,481.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,535.61` vs AEMO Baseline `A$36,518.43` (**-4,982.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,214,536.65` (`51.1 MWh`) vs AEMO Baseline `A$996,428.64` (`54.9 MWh`) (**+218,108.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.17 | 11.22 | -30.6% |
| QLD1 | 14.14 | 10.33 | -26.9% |
| SA1 | 40.10 | 33.68 | -16.0% |
| TAS1 | 15.23 | 11.92 | -21.7% |
| VIC1 | 15.56 | 12.56 | -19.3% |
