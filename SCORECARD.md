## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2404` (`v3`: 825 · `v4`: 1516 · `v5`: 63)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,176,036.50` vs AEMO Baseline `A$944,074.03` (**+231,962.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,158,316.46` vs AEMO Baseline `A$926,070.46` (**+232,246.00**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,582.23` vs AEMO Baseline `A$34,396.29` (**-4,814.06**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,160,122.45` (`181.0 MWh`) vs AEMO Baseline `A$949,598.80` (`402.0 MWh`) (**+210,523.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.71 | 11.42 | -31.6% |
| QLD1 | 14.59 | 10.70 | -26.7% |
| SA1 | 43.85 | 36.89 | -15.9% |
| TAS1 | 15.72 | 12.13 | -22.9% |
| VIC1 | 15.97 | 12.85 | -19.6% |
