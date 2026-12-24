## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4277` (`v3`: 825 · `v4`: 1516 · `v5`: 1936)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,878,584.27` vs AEMO Baseline `A$1,577,111.84` (**+301,472.43**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,846,646.20` vs AEMO Baseline `A$1,546,062.82` (**+300,583.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,283.37` vs AEMO Baseline `A$52,432.73` (**-6,149.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,895,259.58` (`731.1 MWh`) vs AEMO Baseline `A$1,594,499.63` (`647.0 MWh`) (**+300,759.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.38 | 9.88 | -26.2% |
| QLD1 | 11.53 | 8.56 | -25.7% |
| SA1 | 32.03 | 26.52 | -17.2% |
| TAS1 | 19.39 | 13.77 | -29.0% |
| VIC1 | 25.09 | 18.03 | -28.1% |
