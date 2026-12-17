## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2340` (`v3`: 825 · `v4`: 1515)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,161,850.31` vs AEMO Baseline `A$921,135.73` (**+240,714.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,144,446.94` vs AEMO Baseline `A$903,423.82` (**+241,023.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,033.54` vs AEMO Baseline `A$33,830.19` (**-4,796.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,145,439.37` (`340.6 MWh`) vs AEMO Baseline `A$947,862.35` (`584.6 MWh`) (**+197,577.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.68 | 11.43 | -31.5% |
| QLD1 | 14.73 | 10.74 | -27.1% |
| SA1 | 44.73 | 37.68 | -15.8% |
| TAS1 | 15.83 | 12.21 | -22.9% |
| VIC1 | 16.01 | 12.85 | -19.7% |
