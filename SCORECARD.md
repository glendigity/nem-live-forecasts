## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4443` (`v3`: 825 · `v4`: 1516 · `v5`: 2102)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,904,571.69` vs AEMO Baseline `A$1,593,102.45` (**+311,469.24**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,871,801.26` vs AEMO Baseline `A$1,561,320.10` (**+310,481.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,059.18` vs AEMO Baseline `A$53,184.74` (**-6,125.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,919,573.87` (`562.0 MWh`) vs AEMO Baseline `A$1,614,526.79` (`453.6 MWh`) (**+305,047.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.16 | 9.79 | -25.6% |
| QLD1 | 11.28 | 8.40 | -25.5% |
| SA1 | 31.07 | 25.76 | -17.1% |
| TAS1 | 19.37 | 13.72 | -29.2% |
| VIC1 | 24.84 | 17.79 | -28.4% |
