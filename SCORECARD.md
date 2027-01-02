## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6735` (`v3`: 825 · `v4`: 1516 · `v5`: 4394)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,650,714.03` vs AEMO Baseline `A$2,150,382.04` (**+500,331.98**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,600,756.36` vs AEMO Baseline `A$2,104,351.70` (**+496,404.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,962.01` vs AEMO Baseline `A$75,191.97` (**-9,229.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,993.28` (`657.6 MWh`) vs AEMO Baseline `A$2,207,639.66` (`824.0 MWh`) (**+474,353.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.46 | 8.88 | -22.5% |
| QLD1 | 10.48 | 7.82 | -25.4% |
| SA1 | 25.98 | 21.26 | -18.2% |
| TAS1 | 18.83 | 13.17 | -30.0% |
| VIC1 | 21.72 | 15.47 | -28.8% |
