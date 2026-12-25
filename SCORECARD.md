## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4686` (`v3`: 825 · `v4`: 1516 · `v5`: 2345)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,932,089.00` vs AEMO Baseline `A$1,610,931.14` (**+321,157.85**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,898,244.18` vs AEMO Baseline `A$1,578,255.65` (**+319,988.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,288.25` vs AEMO Baseline `A$54,416.75` (**-6,128.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,946,532.43` (`450.2 MWh`) vs AEMO Baseline `A$1,632,672.40` (`440.9 MWh`) (**+313,860.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.92 | 9.66 | -25.3% |
| QLD1 | 10.95 | 8.17 | -25.5% |
| SA1 | 29.69 | 24.65 | -17.0% |
| TAS1 | 19.30 | 13.56 | -29.7% |
| VIC1 | 23.97 | 17.19 | -28.3% |
