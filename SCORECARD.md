## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2554` (`v3`: 825 · `v4`: 1516 · `v5`: 213)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,193,559.50` vs AEMO Baseline `A$978,528.66` (**+215,030.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,174,841.73` vs AEMO Baseline `A$959,444.82` (**+215,396.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,955.99` vs AEMO Baseline `A$35,784.11` (**-4,828.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,188,079.44` (`486.7 MWh`) vs AEMO Baseline `A$969,034.60` (`551.9 MWh`) (**+219,044.85**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.41 | 11.42 | -30.4% |
| QLD1 | 14.54 | 10.61 | -27.0% |
| SA1 | 41.92 | 35.32 | -15.8% |
| TAS1 | 15.55 | 12.12 | -22.0% |
| VIC1 | 15.58 | 12.62 | -19.0% |
