## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4624` (`v3`: 825 · `v4`: 1516 · `v5`: 2283)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,914,089.13` vs AEMO Baseline `A$1,600,834.67` (**+313,254.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,880,768.71` vs AEMO Baseline `A$1,568,550.85` (**+312,217.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,106.65` vs AEMO Baseline `A$54,236.22` (**-6,129.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,938,313.08` (`768.1 MWh`) vs AEMO Baseline `A$1,630,379.60` (`681.8 MWh`) (**+307,933.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.00 | 9.71 | -25.3% |
| QLD1 | 11.02 | 8.22 | -25.4% |
| SA1 | 30.04 | 24.93 | -17.0% |
| TAS1 | 19.26 | 13.62 | -29.3% |
| VIC1 | 24.25 | 17.37 | -28.4% |
