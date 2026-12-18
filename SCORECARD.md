## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2756` (`v3`: 825 · `v4`: 1516 · `v5`: 415)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,818.52` vs AEMO Baseline `A$1,021,125.85` (**+221,692.67**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,222,941.39` vs AEMO Baseline `A$1,000,974.06` (**+221,967.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,863.70` vs AEMO Baseline `A$36,843.65` (**-4,979.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,247,360.08` (`145.5 MWh`) vs AEMO Baseline `A$1,028,186.24` (`112.5 MWh`) (**+219,173.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.11 | 11.22 | -30.4% |
| QLD1 | 14.03 | 10.27 | -26.8% |
| SA1 | 39.53 | 33.28 | -15.8% |
| TAS1 | 15.13 | 11.93 | -21.2% |
| VIC1 | 15.52 | 12.61 | -18.7% |
