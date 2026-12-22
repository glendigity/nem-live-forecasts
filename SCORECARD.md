## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3635` (`v3`: 825 · `v4`: 1516 · `v5`: 1294)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,536,168.46` vs AEMO Baseline `A$1,285,855.31` (**+250,313.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,509,631.79` vs AEMO Baseline `A$1,259,365.44` (**+250,266.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,468.38` vs AEMO Baseline `A$45,420.53` (**-5,952.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,546,477.91` (`394.1 MWh`) vs AEMO Baseline `A$1,288,337.15` (`236.6 MWh`) (**+258,140.75**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.22 | 10.25 | -27.9% |
| QLD1 | 12.17 | 9.01 | -25.9% |
| SA1 | 33.46 | 27.52 | -17.8% |
| TAS1 | 16.69 | 12.84 | -23.1% |
| VIC1 | 18.99 | 13.69 | -27.9% |
