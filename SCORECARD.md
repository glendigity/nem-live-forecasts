## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3901` (`v3`: 825 · `v4`: 1516 · `v5`: 1560)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,821,971.13` vs AEMO Baseline `A$1,535,896.62` (**+286,074.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,792,312.29` vs AEMO Baseline `A$1,506,624.74` (**+285,687.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,491.70` vs AEMO Baseline `A$50,567.11` (**-6,075.41**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,846,747.73` (`575.4 MWh`) vs AEMO Baseline `A$1,557,868.40` (`294.5 MWh`) (**+288,879.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.71 | 10.01 | -27.0% |
| QLD1 | 11.78 | 8.75 | -25.7% |
| SA1 | 34.29 | 28.28 | -17.5% |
| TAS1 | 17.77 | 13.88 | -21.9% |
| VIC1 | 26.72 | 19.06 | -28.7% |
