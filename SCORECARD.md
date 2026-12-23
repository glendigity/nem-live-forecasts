## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4059` (`v3`: 825 · `v4`: 1516 · `v5`: 1718)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,844,359.98` vs AEMO Baseline `A$1,545,327.30` (**+299,032.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,813,957.24` vs AEMO Baseline `A$1,515,220.36` (**+298,736.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,094.25` vs AEMO Baseline `A$51,200.49` (**-6,106.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,856,352.05` (`592.3 MWh`) vs AEMO Baseline `A$1,565,725.97` (`512.5 MWh`) (**+290,626.09**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.56 | 9.97 | -26.5% |
| QLD1 | 11.66 | 8.68 | -25.5% |
| SA1 | 33.18 | 27.40 | -17.4% |
| TAS1 | 19.23 | 13.76 | -28.4% |
| VIC1 | 25.85 | 18.52 | -28.4% |
