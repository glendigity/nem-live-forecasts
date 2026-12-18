## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2655` (`v3`: 825 · `v4`: 1516 · `v5`: 314)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,236,891.48` vs AEMO Baseline `A$1,000,264.55` (**+236,626.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,217,369.57` vs AEMO Baseline `A$980,572.38` (**+236,797.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,400.79` vs AEMO Baseline `A$36,308.98` (**-4,908.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,213,320.59` (`129.5 MWh`) vs AEMO Baseline `A$998,041.24` (`310.1 MWh`) (**+215,279.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.31 | 11.37 | -30.3% |
| QLD1 | 14.37 | 10.49 | -27.0% |
| SA1 | 40.71 | 34.20 | -16.0% |
| TAS1 | 15.41 | 12.02 | -22.0% |
| VIC1 | 15.51 | 12.53 | -19.2% |
