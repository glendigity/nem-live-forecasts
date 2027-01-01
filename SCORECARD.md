## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6330` (`v3`: 825 · `v4`: 1516 · `v5`: 3989)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,534,243.27` vs AEMO Baseline `A$2,091,896.90` (**+442,346.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,486,875.68` vs AEMO Baseline `A$2,047,788.17` (**+439,087.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,164.53` vs AEMO Baseline `A$72,043.99` (**-8,879.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,550,040.21` (`557.3 MWh`) vs AEMO Baseline `A$2,119,832.16` (`528.8 MWh`) (**+430,208.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.80 | 9.13 | -22.7% |
| QLD1 | 10.82 | 8.05 | -25.6% |
| SA1 | 26.50 | 21.42 | -19.2% |
| TAS1 | 19.33 | 13.50 | -30.2% |
| VIC1 | 22.38 | 16.09 | -28.1% |
