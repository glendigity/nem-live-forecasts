## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5644` (`v3`: 825 · `v4`: 1516 · `v5`: 3303)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,334,924.63` vs AEMO Baseline `A$1,936,152.46` (**+398,772.17**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,373.63` vs AEMO Baseline `A$1,896,246.64` (**+396,126.99**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,959.27` vs AEMO Baseline `A$63,901.98` (**-7,942.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,326,599.72` (`322.7 MWh`) vs AEMO Baseline `A$1,944,758.02` (`354.6 MWh`) (**+381,841.69**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.24 | 9.32 | -23.8% |
| QLD1 | 10.81 | 8.10 | -25.0% |
| SA1 | 27.68 | 22.35 | -19.2% |
| TAS1 | 19.63 | 13.60 | -30.7% |
| VIC1 | 24.19 | 17.37 | -28.2% |
