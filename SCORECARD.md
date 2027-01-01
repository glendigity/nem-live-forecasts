## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6426` (`v3`: 825 · `v4`: 1516 · `v5`: 4085)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,553,117.78` vs AEMO Baseline `A$2,097,598.16` (**+455,519.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,505,131.29` vs AEMO Baseline `A$2,053,011.50` (**+452,119.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,818.70` vs AEMO Baseline `A$72,626.63` (**-8,807.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,598,094.16` (`877.1 MWh`) vs AEMO Baseline `A$2,153,019.75` (`852.4 MWh`) (**+445,074.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.70 | 9.05 | -22.6% |
| QLD1 | 10.72 | 8.00 | -25.4% |
| SA1 | 26.46 | 21.40 | -19.1% |
| TAS1 | 19.23 | 13.44 | -30.1% |
| VIC1 | 22.39 | 15.96 | -28.7% |
