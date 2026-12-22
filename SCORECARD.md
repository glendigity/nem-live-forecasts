## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3703` (`v3`: 825 · `v4`: 1516 · `v5`: 1362)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,743,225.16` vs AEMO Baseline `A$1,463,512.80` (**+279,712.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,715,319.26` vs AEMO Baseline `A$1,435,673.66` (**+279,645.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,640.98` vs AEMO Baseline `A$48,623.58` (**-5,982.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,780,593.08` (`701.7 MWh`) vs AEMO Baseline `A$1,495,126.90` (`594.3 MWh`) (**+285,466.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.08 | 10.22 | -27.5% |
| QLD1 | 12.05 | 8.95 | -25.7% |
| SA1 | 35.41 | 29.14 | -17.7% |
| TAS1 | 17.90 | 13.97 | -22.0% |
| VIC1 | 26.77 | 19.24 | -28.1% |
