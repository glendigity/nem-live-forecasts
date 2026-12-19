## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2836` (`v3`: 825 · `v4`: 1516 · `v5`: 495)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,261,052.95` vs AEMO Baseline `A$1,035,622.57` (**+225,430.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,240,625.56` vs AEMO Baseline `A$1,014,845.51` (**+225,780.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,603.78` vs AEMO Baseline `A$37,510.29` (**-4,906.51**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,273,332.61` (`552.5 MWh`) vs AEMO Baseline `A$1,054,847.01` (`605.4 MWh`) (**+218,485.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.95 | 11.26 | -29.4% |
| QLD1 | 13.85 | 10.20 | -26.4% |
| SA1 | 38.76 | 32.71 | -15.6% |
| TAS1 | 14.97 | 11.91 | -20.5% |
| VIC1 | 15.32 | 12.56 | -18.0% |
