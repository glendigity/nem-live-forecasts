## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3505` (`v3`: 825 · `v4`: 1516 · `v5`: 1164)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,499,913.30` vs AEMO Baseline `A$1,239,205.72` (**+260,707.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,474,505.80` vs AEMO Baseline `A$1,213,960.86` (**+260,544.94**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,728.71` vs AEMO Baseline `A$44,720.66` (**-5,991.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,506,295.58` (`281.1 MWh`) vs AEMO Baseline `A$1,258,878.88` (`366.3 MWh`) (**+247,416.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.50 | 10.45 | -27.9% |
| QLD1 | 12.48 | 9.22 | -26.1% |
| SA1 | 34.27 | 28.22 | -17.7% |
| TAS1 | 16.32 | 12.52 | -23.3% |
| VIC1 | 17.79 | 13.13 | -26.2% |
