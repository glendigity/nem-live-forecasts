## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2619` (`v3`: 825 · `v4`: 1516 · `v5`: 278)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,217,988.63` vs AEMO Baseline `A$973,320.26` (**+244,668.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,198,732.14` vs AEMO Baseline `A$953,969.75` (**+244,762.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,304.07` vs AEMO Baseline `A$36,219.81` (**-4,915.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,216,270.21` (`417.4 MWh`) vs AEMO Baseline `A$997,448.43` (`663.9 MWh`) (**+218,821.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.39 | 11.44 | -30.2% |
| QLD1 | 14.52 | 10.58 | -27.1% |
| SA1 | 41.04 | 34.56 | -15.8% |
| TAS1 | 15.46 | 12.06 | -22.0% |
| VIC1 | 15.46 | 12.52 | -19.0% |
