## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4826` (`v3`: 825 · `v4`: 1516 · `v5`: 2485)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,942,273.78` vs AEMO Baseline `A$1,621,254.04` (**+321,019.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,907,432.93` vs AEMO Baseline `A$1,587,722.67` (**+319,710.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,106.12` vs AEMO Baseline `A$55,296.44` (**-6,190.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,994,904.35` (`922.0 MWh`) vs AEMO Baseline `A$1,671,877.99` (`812.0 MWh`) (**+323,026.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.78 | 9.57 | -25.1% |
| QLD1 | 10.80 | 8.08 | -25.2% |
| SA1 | 29.03 | 24.11 | -17.0% |
| TAS1 | 19.66 | 13.49 | -31.4% |
| VIC1 | 23.50 | 16.87 | -28.2% |
