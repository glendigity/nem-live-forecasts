## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6272` (`v3`: 825 · `v4`: 1516 · `v5`: 3931)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,500,680.52` vs AEMO Baseline `A$2,072,043.66` (**+428,636.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,454,010.28` vs AEMO Baseline `A$2,028,416.80` (**+425,593.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,665.89` vs AEMO Baseline `A$71,616.65` (**-8,950.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,498,696.69` (`248.4 MWh`) vs AEMO Baseline `A$2,094,337.95` (`419.0 MWh`) (**+404,358.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.15 | -22.8% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.37 | 21.43 | -18.7% |
| TAS1 | 19.39 | 13.48 | -30.5% |
| VIC1 | 22.52 | 16.18 | -28.2% |
