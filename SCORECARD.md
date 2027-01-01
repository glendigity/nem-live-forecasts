## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6324` (`v3`: 825 · `v4`: 1516 · `v5`: 3983)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,533,395.16` vs AEMO Baseline `A$2,091,364.56` (**+442,030.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,486,069.23` vs AEMO Baseline `A$2,047,272.50` (**+438,796.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,092.54` vs AEMO Baseline `A$71,972.00` (**-8,879.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,549,161.77` (`518.9 MWh`) vs AEMO Baseline `A$2,119,244.50` (`513.5 MWh`) (**+429,917.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.81 | 9.14 | -22.7% |
| QLD1 | 10.83 | 8.06 | -25.6% |
| SA1 | 26.44 | 21.40 | -19.1% |
| TAS1 | 19.34 | 13.51 | -30.2% |
| VIC1 | 22.40 | 16.10 | -28.1% |
