## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3271` (`v3`: 825 · `v4`: 1516 · `v5`: 930)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,383,408.93` vs AEMO Baseline `A$1,121,008.34` (**+262,400.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,359,993.34` vs AEMO Baseline `A$1,097,724.12` (**+262,269.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,913.98` vs AEMO Baseline `A$42,690.24` (**-5,776.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,366,571.32` (`142.8 MWh`) vs AEMO Baseline `A$1,129,787.13` (`375.2 MWh`) (**+236,784.19**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.79 | 10.55 | -28.7% |
| QLD1 | 12.69 | 9.44 | -25.6% |
| SA1 | 34.76 | 29.23 | -15.9% |
| TAS1 | 14.90 | 11.62 | -22.0% |
| VIC1 | 15.89 | 12.23 | -23.0% |
