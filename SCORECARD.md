## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6029` (`v3`: 825 · `v4`: 1516 · `v5`: 3688)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,405,335.60` vs AEMO Baseline `A$2,008,823.40` (**+396,512.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,360,520.98` vs AEMO Baseline `A$1,966,932.69` (**+393,588.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,804.77` vs AEMO Baseline `A$69,623.62` (**-8,818.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,416,458.16` (`291.7 MWh`) vs AEMO Baseline `A$2,018,512.58` (`102.6 MWh`) (**+397,945.58**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.24 | -23.3% |
| QLD1 | 10.95 | 8.13 | -25.7% |
| SA1 | 26.73 | 21.61 | -19.1% |
| TAS1 | 19.75 | 13.57 | -31.3% |
| VIC1 | 23.08 | 16.58 | -28.2% |
