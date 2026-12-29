## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5730` (`v3`: 825 · `v4`: 1516 · `v5`: 3389)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,339,062.59` vs AEMO Baseline `A$1,946,028.79` (**+393,033.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,296,297.88` vs AEMO Baseline `A$1,905,878.90` (**+390,418.99**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,367.58` vs AEMO Baseline `A$64,931.95` (**-8,564.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,327,757.23` (`226.7 MWh`) vs AEMO Baseline `A$1,946,754.15` (`230.5 MWh`) (**+381,003.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.24 | -23.7% |
| QLD1 | 10.78 | 8.08 | -25.0% |
| SA1 | 27.38 | 22.11 | -19.2% |
| TAS1 | 20.02 | 13.79 | -31.1% |
| VIC1 | 23.85 | 17.13 | -28.2% |
