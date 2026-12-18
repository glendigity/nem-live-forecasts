## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2595` (`v3`: 825 · `v4`: 1516 · `v5`: 254)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,207,508.75` vs AEMO Baseline `A$971,038.66` (**+236,470.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,188,417.68` vs AEMO Baseline `A$951,713.16` (**+236,704.52**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,251.18` vs AEMO Baseline `A$36,139.20` (**-4,888.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,218,702.84` (`580.1 MWh`) vs AEMO Baseline `A$996,603.95` (`691.0 MWh`) (**+222,098.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.42 | 11.48 | -30.1% |
| QLD1 | 14.59 | 10.63 | -27.2% |
| SA1 | 41.31 | 34.81 | -15.7% |
| TAS1 | 15.51 | 12.11 | -21.9% |
| VIC1 | 15.49 | 12.57 | -18.8% |
