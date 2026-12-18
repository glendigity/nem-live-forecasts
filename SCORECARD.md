## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2489` (`v3`: 825 · `v4`: 1516 · `v5`: 148)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,478.60` vs AEMO Baseline `A$959,992.10` (**+217,486.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,222.50` vs AEMO Baseline `A$941,455.19` (**+217,767.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,146.29` vs AEMO Baseline `A$35,031.07` (**-4,884.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,179,572.92` (`201.6 MWh`) vs AEMO Baseline `A$962,916.06` (`208.1 MWh`) (**+216,656.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.38 | 11.27 | -31.2% |
| QLD1 | 14.31 | 10.51 | -26.5% |
| SA1 | 42.83 | 36.05 | -15.8% |
| TAS1 | 15.56 | 12.03 | -22.6% |
| VIC1 | 15.80 | 12.70 | -19.6% |
