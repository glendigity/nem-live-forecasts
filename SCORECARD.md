## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3715` (`v3`: 825 · `v4`: 1516 · `v5`: 1374)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,776,222.34` vs AEMO Baseline `A$1,477,924.45` (**+298,297.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,747,974.78` vs AEMO Baseline `A$1,449,868.63` (**+298,106.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,682.26` vs AEMO Baseline `A$48,676.34` (**-5,994.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,784,969.41` (`464.9 MWh`) vs AEMO Baseline `A$1,503,671.28` (`560.0 MWh`) (**+281,298.13**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.06 | 10.20 | -27.5% |
| QLD1 | 12.03 | 8.93 | -25.7% |
| SA1 | 35.44 | 29.15 | -17.8% |
| TAS1 | 17.95 | 14.03 | -21.8% |
| VIC1 | 27.44 | 19.50 | -28.9% |
