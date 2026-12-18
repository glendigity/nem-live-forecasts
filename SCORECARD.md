## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2625` (`v3`: 825 · `v4`: 1516 · `v5`: 284)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,217,988.63` vs AEMO Baseline `A$973,320.26` (**+244,668.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,198,732.14` vs AEMO Baseline `A$953,969.75` (**+244,762.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,325.39` vs AEMO Baseline `A$36,241.13` (**-4,915.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,215,058.82` (`417.4 MWh`) vs AEMO Baseline `A$996,370.24` (`663.9 MWh`) (**+218,688.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.38 | 11.43 | -30.2% |
| QLD1 | 14.50 | 10.57 | -27.1% |
| SA1 | 40.95 | 34.49 | -15.8% |
| TAS1 | 15.45 | 12.04 | -22.0% |
| VIC1 | 15.44 | 12.51 | -19.0% |
