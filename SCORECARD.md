## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6260` (`v3`: 825 · `v4`: 1516 · `v5`: 3919)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,482,583.58` vs AEMO Baseline `A$2,050,191.00` (**+432,392.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,436,171.67` vs AEMO Baseline `A$2,006,872.47` (**+429,299.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,658.32` vs AEMO Baseline `A$71,598.74` (**-8,940.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,501,420.70` (`528.6 MWh`) vs AEMO Baseline `A$2,099,029.15` (`753.5 MWh`) (**+402,391.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.16 | -22.8% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.40 | 21.46 | -18.7% |
| TAS1 | 19.41 | 13.49 | -30.5% |
| VIC1 | 22.55 | 16.20 | -28.1% |
