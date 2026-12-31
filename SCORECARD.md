## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6098` (`v3`: 825 · `v4`: 1516 · `v5`: 3757)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,436,986.77` vs AEMO Baseline `A$2,037,169.22` (**+399,817.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,391,412.42` vs AEMO Baseline `A$1,994,363.25` (**+397,049.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,276.77` vs AEMO Baseline `A$70,094.78` (**-8,818.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,459,638.35` (`726.3 MWh`) vs AEMO Baseline `A$2,064,198.67` (`765.8 MWh`) (**+395,439.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.96 | 9.22 | -22.9% |
| QLD1 | 10.98 | 8.16 | -25.7% |
| SA1 | 26.67 | 21.67 | -18.8% |
| TAS1 | 19.73 | 13.66 | -30.8% |
| VIC1 | 22.93 | 16.48 | -28.2% |
