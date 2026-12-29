## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5596` (`v3`: 825 · `v4`: 1516 · `v5`: 3255)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,275,765.85` vs AEMO Baseline `A$1,889,612.73` (**+386,153.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,234,076.36` vs AEMO Baseline `A$1,850,465.50` (**+383,610.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,099.35` vs AEMO Baseline `A$62,743.54` (**-7,644.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,286,854.88` (`571.0 MWh`) vs AEMO Baseline `A$1,918,361.66` (`641.8 MWh`) (**+368,493.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.20 | 9.30 | -23.7% |
| QLD1 | 10.66 | 7.99 | -25.1% |
| SA1 | 27.76 | 22.42 | -19.2% |
| TAS1 | 19.49 | 13.57 | -30.4% |
| VIC1 | 23.74 | 17.25 | -27.4% |
