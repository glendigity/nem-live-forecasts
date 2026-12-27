## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5136` (`v3`: 825 · `v4`: 1516 · `v5`: 2795)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,086,243.54` vs AEMO Baseline `A$1,719,445.10` (**+366,798.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,048,568.25` vs AEMO Baseline `A$1,683,723.59` (**+364,844.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,698.88` vs AEMO Baseline `A$57,247.73` (**-6,548.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,088,178.19` (`380.1 MWh`) vs AEMO Baseline `A$1,744,782.24` (`530.6 MWh`) (**+343,395.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.53 | 9.43 | -24.7% |
| QLD1 | 10.62 | 7.97 | -24.9% |
| SA1 | 27.85 | 23.12 | -17.0% |
| TAS1 | 18.97 | 13.18 | -30.5% |
| VIC1 | 22.56 | 16.28 | -27.8% |
