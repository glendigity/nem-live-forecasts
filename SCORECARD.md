## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3458` (`v3`: 825 · `v4`: 1516 · `v5`: 1117)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,495,830.27` vs AEMO Baseline `A$1,238,353.26` (**+257,477.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,470,549.85` vs AEMO Baseline `A$1,213,315.71` (**+257,234.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,590.72` vs AEMO Baseline `A$44,575.84` (**-5,985.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,492,598.41` (`335.4 MWh`) vs AEMO Baseline `A$1,248,046.44` (`407.2 MWh`) (**+244,551.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.59 | 10.54 | -27.7% |
| QLD1 | 12.60 | 9.31 | -26.1% |
| SA1 | 34.59 | 28.52 | -17.6% |
| TAS1 | 16.43 | 12.62 | -23.2% |
| VIC1 | 17.85 | 13.19 | -26.1% |
