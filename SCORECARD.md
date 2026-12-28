## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5316` (`v3`: 825 · `v4`: 1516 · `v5`: 2975)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,106,602.38` vs AEMO Baseline `A$1,740,509.37` (**+366,093.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,067,681.72` vs AEMO Baseline `A$1,703,811.39` (**+363,870.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,928.69` vs AEMO Baseline `A$59,059.06` (**-7,130.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,139,023.47` (`667.1 MWh`) vs AEMO Baseline `A$1,778,952.79` (`645.0 MWh`) (**+360,070.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.37 | 9.38 | -24.1% |
| QLD1 | 10.46 | 7.87 | -24.8% |
| SA1 | 28.19 | 22.79 | -19.2% |
| TAS1 | 18.68 | 13.00 | -30.4% |
| VIC1 | 22.20 | 15.97 | -28.1% |
