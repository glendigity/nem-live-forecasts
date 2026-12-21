## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3464` (`v3`: 825 · `v4`: 1516 · `v5`: 1123)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,495,830.27` vs AEMO Baseline `A$1,239,071.68` (**+256,758.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,470,549.85` vs AEMO Baseline `A$1,214,025.79` (**+256,524.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,622.21` vs AEMO Baseline `A$44,612.85` (**-5,990.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,493,620.89` (`335.4 MWh`) vs AEMO Baseline `A$1,248,654.44` (`398.2 MWh`) (**+244,966.46**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.57 | 10.53 | -27.8% |
| QLD1 | 12.59 | 9.30 | -26.1% |
| SA1 | 34.55 | 28.48 | -17.6% |
| TAS1 | 16.41 | 12.60 | -23.2% |
| VIC1 | 17.82 | 13.18 | -26.1% |
