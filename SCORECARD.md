## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2427` (`v3`: 825 · `v4`: 1516 · `v5`: 86)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,511.28` vs AEMO Baseline `A$946,538.78` (**+230,972.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,677.08` vs AEMO Baseline `A$928,418.53` (**+231,258.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,772.68` vs AEMO Baseline `A$34,603.76` (**-4,831.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,159,326.99` (`191.0 MWh`) vs AEMO Baseline `A$950,021.44` (`392.5 MWh`) (**+209,305.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.62 | 11.38 | -31.5% |
| QLD1 | 14.53 | 10.66 | -26.6% |
| SA1 | 43.55 | 36.64 | -15.9% |
| TAS1 | 15.72 | 12.14 | -22.8% |
| VIC1 | 15.95 | 12.82 | -19.6% |
