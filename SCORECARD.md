## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5860` (`v3`: 825 · `v4`: 1516 · `v5`: 3519)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,324,663.73` vs AEMO Baseline `A$1,936,490.94` (**+388,172.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,280,923.25` vs AEMO Baseline `A$1,895,596.41` (**+385,326.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,352.15` vs AEMO Baseline `A$66,959.10` (**-8,606.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,354,734.01` (`831.1 MWh`) vs AEMO Baseline `A$1,961,497.87` (`736.0 MWh`) (**+393,236.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.06 | 9.31 | -22.8% |
| QLD1 | 10.91 | 8.10 | -25.8% |
| SA1 | 27.16 | 21.97 | -19.1% |
| TAS1 | 20.01 | 13.71 | -31.5% |
| VIC1 | 23.46 | 16.84 | -28.2% |
