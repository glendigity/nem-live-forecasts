## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6689` (`v3`: 825 · `v4`: 1516 · `v5`: 4348)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,640,262.82` vs AEMO Baseline `A$2,149,663.63` (**+490,599.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,590,438.49` vs AEMO Baseline `A$2,103,641.62` (**+486,796.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,850.57` vs AEMO Baseline `A$75,082.70` (**-9,232.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,234.22` (`802.3 MWh`) vs AEMO Baseline `A$2,205,511.74` (`833.0 MWh`) (**+475,722.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.49 | 8.90 | -22.5% |
| QLD1 | 10.51 | 7.83 | -25.4% |
| SA1 | 26.12 | 21.37 | -18.2% |
| TAS1 | 18.94 | 13.25 | -30.1% |
| VIC1 | 21.84 | 15.55 | -28.8% |
