## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3429` (`v3`: 825 · `v4`: 1516 · `v5`: 1088)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,437,530.44` vs AEMO Baseline `A$1,185,468.88` (**+252,061.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,412,588.81` vs AEMO Baseline `A$1,160,703.63` (**+251,885.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,589.78` vs AEMO Baseline `A$44,534.13` (**-5,944.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,452,939.54` (`635.9 MWh`) vs AEMO Baseline `A$1,198,178.87` (`585.5 MWh`) (**+254,760.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.63 | 10.59 | -27.6% |
| QLD1 | 12.68 | 9.35 | -26.2% |
| SA1 | 34.65 | 28.59 | -17.5% |
| TAS1 | 16.05 | 12.36 | -23.0% |
| VIC1 | 17.15 | 12.86 | -25.0% |
