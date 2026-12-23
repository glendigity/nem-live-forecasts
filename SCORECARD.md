## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3885` (`v3`: 825 · `v4`: 1516 · `v5`: 1544)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,821,905.05` vs AEMO Baseline `A$1,541,862.41` (**+280,042.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,792,299.91` vs AEMO Baseline `A$1,512,715.53` (**+279,584.37**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,419.54` vs AEMO Baseline `A$50,494.80` (**-6,075.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,843,189.01` (`542.6 MWh`) vs AEMO Baseline `A$1,555,021.65` (`195.9 MWh`) (**+288,167.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.73 | 10.00 | -27.2% |
| QLD1 | 11.79 | 8.77 | -25.7% |
| SA1 | 34.43 | 28.38 | -17.6% |
| TAS1 | 17.81 | 13.92 | -21.9% |
| VIC1 | 26.83 | 19.13 | -28.7% |
