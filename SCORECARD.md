## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2901` (`v3`: 825 · `v4`: 1516 · `v5`: 560)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,273,825.26` vs AEMO Baseline `A$1,037,267.35` (**+236,557.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,252,939.53` vs AEMO Baseline `A$1,016,127.29` (**+236,812.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,946.39` vs AEMO Baseline `A$37,910.42` (**-4,964.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,293,991.24` (`657.4 MWh`) vs AEMO Baseline `A$1,077,904.39` (`856.5 MWh`) (**+216,086.85**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.75 | 11.15 | -29.2% |
| QLD1 | 13.66 | 10.08 | -26.2% |
| SA1 | 38.03 | 32.07 | -15.7% |
| TAS1 | 14.84 | 11.83 | -20.3% |
| VIC1 | 15.13 | 12.45 | -17.7% |
