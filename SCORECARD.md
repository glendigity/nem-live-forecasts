## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6361` (`v3`: 825 · `v4`: 1516 · `v5`: 4020)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,539,287.09` vs AEMO Baseline `A$2,096,406.25` (**+442,880.85**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,491,736.17` vs AEMO Baseline `A$2,052,172.52` (**+439,563.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,376.67` vs AEMO Baseline `A$72,257.89` (**-8,881.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,555,112.83` (`692.9 MWh`) vs AEMO Baseline `A$2,124,430.42` (`610.6 MWh`) (**+430,682.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.76 | 9.11 | -22.6% |
| QLD1 | 10.78 | 8.02 | -25.6% |
| SA1 | 26.60 | 21.53 | -19.1% |
| TAS1 | 19.32 | 13.50 | -30.1% |
| VIC1 | 22.46 | 16.06 | -28.5% |
