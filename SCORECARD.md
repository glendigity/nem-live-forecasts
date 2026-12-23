## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4070` (`v3`: 825 · `v4`: 1516 · `v5`: 1729)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,851,054.08` vs AEMO Baseline `A$1,550,070.02` (**+300,984.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,820,540.08` vs AEMO Baseline `A$1,519,904.74` (**+300,635.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,138.06` vs AEMO Baseline `A$51,244.84` (**-6,106.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,854,399.74` (`511.0 MWh`) vs AEMO Baseline `A$1,564,543.87` (`449.3 MWh`) (**+289,855.87**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.54 | 9.95 | -26.5% |
| QLD1 | 11.63 | 8.66 | -25.5% |
| SA1 | 33.10 | 27.34 | -17.4% |
| TAS1 | 19.32 | 13.76 | -28.8% |
| VIC1 | 25.79 | 18.48 | -28.3% |
