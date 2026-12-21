## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3406` (`v3`: 825 · `v4`: 1516 · `v5`: 1065)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,367,249.38` vs AEMO Baseline `A$1,098,337.43` (**+268,911.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,342,519.95` vs AEMO Baseline `A$1,073,813.84` (**+268,706.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,420.70` vs AEMO Baseline `A$44,275.35` (**-5,854.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,433,308.26` (`834.1 MWh`) vs AEMO Baseline `A$1,156,731.83` (`764.1 MWh`) (**+276,576.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.69 | 10.62 | -27.7% |
| QLD1 | 12.74 | 9.39 | -26.3% |
| SA1 | 34.67 | 28.63 | -17.4% |
| TAS1 | 15.03 | 11.62 | -22.6% |
| VIC1 | 15.96 | 12.28 | -23.1% |
