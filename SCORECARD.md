## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6432` (`v3`: 825 · `v4`: 1516 · `v5`: 4091)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,554,855.19` vs AEMO Baseline `A$2,097,598.16` (**+457,257.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,506,843.70` vs AEMO Baseline `A$2,053,011.50` (**+453,832.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,834.92` vs AEMO Baseline `A$72,643.05` (**-8,808.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,599,026.54` (`850.0 MWh`) vs AEMO Baseline `A$2,154,337.25` (`852.4 MWh`) (**+444,689.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.69 | 9.05 | -22.6% |
| QLD1 | 10.71 | 7.99 | -25.4% |
| SA1 | 26.44 | 21.38 | -19.1% |
| TAS1 | 19.21 | 13.43 | -30.1% |
| VIC1 | 22.37 | 15.95 | -28.7% |
