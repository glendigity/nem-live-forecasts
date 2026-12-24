## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4244` (`v3`: 825 · `v4`: 1516 · `v5`: 1903)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,872,324.63` vs AEMO Baseline `A$1,575,270.12` (**+297,054.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,840,571.36` vs AEMO Baseline `A$1,544,370.12` (**+296,201.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,180.03` vs AEMO Baseline `A$52,330.33` (**-6,150.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,889,713.14` (`761.3 MWh`) vs AEMO Baseline `A$1,587,978.46` (`543.1 MWh`) (**+301,734.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.46 | 9.94 | -26.2% |
| QLD1 | 11.58 | 8.61 | -25.7% |
| SA1 | 32.22 | 26.68 | -17.2% |
| TAS1 | 19.46 | 13.81 | -29.0% |
| VIC1 | 25.20 | 18.10 | -28.2% |
