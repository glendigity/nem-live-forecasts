## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3242` (`v3`: 825 · `v4`: 1516 · `v5`: 901)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,361,987.21` vs AEMO Baseline `A$1,104,492.05` (**+257,495.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,338,841.62` vs AEMO Baseline `A$1,081,416.17` (**+257,425.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,510.80` vs AEMO Baseline `A$42,283.61` (**-5,772.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,887.73` (`419.0 MWh`) vs AEMO Baseline `A$1,131,183.35` (`584.4 MWh`) (**+236,704.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.88 | 10.62 | -28.6% |
| QLD1 | 12.78 | 9.51 | -25.6% |
| SA1 | 35.00 | 29.44 | -15.9% |
| TAS1 | 14.99 | 11.69 | -22.0% |
| VIC1 | 15.99 | 12.32 | -23.0% |
