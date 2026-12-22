## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3849` (`v3`: 825 · `v4`: 1516 · `v5`: 1508)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,826,843.28` vs AEMO Baseline `A$1,542,534.83` (**+284,308.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,797,699.85` vs AEMO Baseline `A$1,513,625.46` (**+284,074.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,216.74` vs AEMO Baseline `A$50,295.69` (**-6,078.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,838,328.26` (`279.1 MWh`) vs AEMO Baseline `A$1,556,289.70` (`102.4 MWh`) (**+282,038.57**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.78 | 10.01 | -27.3% |
| QLD1 | 11.83 | 8.79 | -25.7% |
| SA1 | 34.70 | 28.61 | -17.6% |
| TAS1 | 17.68 | 13.88 | -21.5% |
| VIC1 | 26.98 | 19.23 | -28.7% |
