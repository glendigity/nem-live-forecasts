## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4767` (`v3`: 825 · `v4`: 1516 · `v5`: 2426)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,937,657.92` vs AEMO Baseline `A$1,616,783.89` (**+320,874.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,903,094.03` vs AEMO Baseline `A$1,583,510.85` (**+319,583.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,918.66` vs AEMO Baseline `A$55,101.23` (**-6,182.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,965,840.15` (`934.2 MWh`) vs AEMO Baseline `A$1,648,595.50` (`841.3 MWh`) (**+317,244.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.83 | 9.62 | -25.0% |
| QLD1 | 10.85 | 8.12 | -25.1% |
| SA1 | 29.26 | 24.30 | -17.0% |
| TAS1 | 19.74 | 13.54 | -31.4% |
| VIC1 | 23.65 | 16.97 | -28.3% |
