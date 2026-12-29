## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5570` (`v3`: 825 · `v4`: 1516 · `v5`: 3229)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,224,509.28` vs AEMO Baseline `A$1,849,943.83` (**+374,565.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,183,436.46` vs AEMO Baseline `A$1,811,279.93` (**+372,156.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$54,007.55` vs AEMO Baseline `A$61,576.28` (**-7,568.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,240,758.62` (`520.9 MWh`) vs AEMO Baseline `A$1,868,469.10` (`564.1 MWh`) (**+372,289.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.16 | 9.26 | -23.9% |
| QLD1 | 10.48 | 7.92 | -24.5% |
| SA1 | 27.80 | 22.47 | -19.2% |
| TAS1 | 19.26 | 13.31 | -30.9% |
| VIC1 | 22.93 | 16.47 | -28.2% |
