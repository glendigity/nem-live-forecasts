## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6378` (`v3`: 825 · `v4`: 1516 · `v5`: 4037)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,545,473.24` vs AEMO Baseline `A$2,097,818.87` (**+447,654.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,497,604.89` vs AEMO Baseline `A$2,053,321.42` (**+444,283.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,601.33` vs AEMO Baseline `A$72,409.03` (**-8,807.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,574,217.47` (`985.5 MWh`) vs AEMO Baseline `A$2,131,383.99` (`853.8 MWh`) (**+442,833.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.75 | 9.10 | -22.6% |
| QLD1 | 10.77 | 8.02 | -25.5% |
| SA1 | 26.60 | 21.53 | -19.1% |
| TAS1 | 19.33 | 13.50 | -30.1% |
| VIC1 | 22.52 | 16.05 | -28.7% |
