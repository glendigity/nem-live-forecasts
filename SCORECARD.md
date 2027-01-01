## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6414` (`v3`: 825 · `v4`: 1516 · `v5`: 4073)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,552,542.12` vs AEMO Baseline `A$2,097,598.16` (**+454,943.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,504,563.96` vs AEMO Baseline `A$2,053,011.50` (**+451,552.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,760.29` vs AEMO Baseline `A$72,567.98` (**-8,807.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,598,880.35` (`886.1 MWh`) vs AEMO Baseline `A$2,153,513.23` (`852.4 MWh`) (**+445,367.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.72 | 9.07 | -22.6% |
| QLD1 | 10.74 | 8.01 | -25.4% |
| SA1 | 26.50 | 21.44 | -19.1% |
| TAS1 | 19.26 | 13.47 | -30.1% |
| VIC1 | 22.43 | 15.99 | -28.7% |
