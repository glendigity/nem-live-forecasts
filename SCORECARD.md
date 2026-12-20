## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3154` (`v3`: 825 · `v4`: 1516 · `v5`: 813)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,340,861.48` vs AEMO Baseline `A$1,098,684.65` (**+242,176.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,317,964.45` vs AEMO Baseline `A$1,075,667.10` (**+242,297.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,839.95` vs AEMO Baseline `A$41,209.99` (**-5,370.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,366,211.06` (`655.1 MWh`) vs AEMO Baseline `A$1,131,346.12` (`647.7 MWh`) (**+234,864.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.09 | 10.79 | -28.5% |
| QLD1 | 13.02 | 9.68 | -25.7% |
| SA1 | 35.74 | 30.07 | -15.9% |
| TAS1 | 15.27 | 11.89 | -22.1% |
| VIC1 | 16.29 | 12.52 | -23.1% |
