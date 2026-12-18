## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2507` (`v3`: 825 · `v4`: 1516 · `v5`: 166)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,582.93` vs AEMO Baseline `A$967,275.34` (**+211,307.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,310.16` vs AEMO Baseline `A$948,615.51` (**+211,694.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,373.26` vs AEMO Baseline `A$35,236.18` (**-4,862.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,179,983.99` (`216.9 MWh`) vs AEMO Baseline `A$963,935.13` (`225.3 MWh`) (**+216,048.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.29 | 11.24 | -31.0% |
| QLD1 | 14.31 | 10.51 | -26.6% |
| SA1 | 42.64 | 35.89 | -15.8% |
| TAS1 | 15.51 | 12.02 | -22.5% |
| VIC1 | 15.74 | 12.67 | -19.5% |
