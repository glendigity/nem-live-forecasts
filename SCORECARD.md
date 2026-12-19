## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3015` (`v3`: 825 · `v4`: 1516 · `v5`: 674)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,305,005.42` vs AEMO Baseline `A$1,073,970.03` (**+231,035.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,283,251.56` vs AEMO Baseline `A$1,052,088.30` (**+231,163.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,449.34` vs AEMO Baseline `A$38,607.72` (**-5,158.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,316,631.08` (`217.4 MWh`) vs AEMO Baseline `A$1,090,071.99` (`269.4 MWh`) (**+226,559.09**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.43 | 10.93 | -29.1% |
| QLD1 | 13.31 | 9.85 | -26.0% |
| SA1 | 36.85 | 31.08 | -15.6% |
| TAS1 | 14.61 | 11.61 | -20.5% |
| VIC1 | 15.12 | 12.29 | -18.7% |
