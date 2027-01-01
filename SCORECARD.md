## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6569` (`v3`: 825 · `v4`: 1516 · `v5`: 4228)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,609,782.38` vs AEMO Baseline `A$2,138,500.15` (**+471,282.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,560,671.55` vs AEMO Baseline `A$2,093,080.15` (**+467,591.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,079.46` vs AEMO Baseline `A$74,561.37` (**-9,481.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,625,751.01` (`512.3 MWh`) vs AEMO Baseline `A$2,167,641.52` (`450.2 MWh`) (**+458,109.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.58 | 8.96 | -22.7% |
| QLD1 | 10.58 | 7.89 | -25.5% |
| SA1 | 26.05 | 21.09 | -19.1% |
| TAS1 | 18.94 | 13.25 | -30.0% |
| VIC1 | 22.04 | 15.71 | -28.8% |
