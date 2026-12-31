## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6219` (`v3`: 825 · `v4`: 1516 · `v5`: 3878)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,460,096.19` vs AEMO Baseline `A$2,043,489.53` (**+416,606.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,413,967.61` vs AEMO Baseline `A$2,000,262.66` (**+413,704.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,082.79` vs AEMO Baseline `A$70,940.74` (**-8,857.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,507,402.58` (`835.9 MWh`) vs AEMO Baseline `A$2,104,063.14` (`852.9 MWh`) (**+403,339.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.88 | 9.18 | -22.7% |
| QLD1 | 10.90 | 8.12 | -25.5% |
| SA1 | 26.52 | 21.56 | -18.7% |
| TAS1 | 19.48 | 13.54 | -30.5% |
| VIC1 | 22.64 | 16.27 | -28.1% |
