## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5988` (`v3`: 825 · `v4`: 1516 · `v5`: 3647)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,393,835.10` vs AEMO Baseline `A$1,971,455.26` (**+422,379.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,349,397.39` vs AEMO Baseline `A$1,930,075.83` (**+419,321.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,503.48` vs AEMO Baseline `A$69,327.73` (**-8,824.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,632.66` (`382.9 MWh`) vs AEMO Baseline `A$2,005,968.55` (`556.8 MWh`) (**+392,664.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.06 | 9.27 | -23.2% |
| QLD1 | 11.00 | 8.17 | -25.7% |
| SA1 | 26.81 | 21.67 | -19.2% |
| TAS1 | 19.81 | 13.59 | -31.4% |
| VIC1 | 23.16 | 16.64 | -28.2% |
