## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3259` (`v3`: 825 · `v4`: 1516 · `v5`: 918)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,367,989.72` vs AEMO Baseline `A$1,109,495.85` (**+258,493.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,344,769.13` vs AEMO Baseline `A$1,086,361.63` (**+258,407.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,835.01` vs AEMO Baseline `A$42,610.79` (**-5,775.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,366,506.26` (`337.6 MWh`) vs AEMO Baseline `A$1,130,914.83` (`521.2 MWh`) (**+235,591.43**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.82 | 10.58 | -28.6% |
| QLD1 | 12.73 | 9.47 | -25.6% |
| SA1 | 34.86 | 29.32 | -15.9% |
| TAS1 | 14.93 | 11.65 | -22.0% |
| VIC1 | 15.92 | 12.27 | -23.0% |
