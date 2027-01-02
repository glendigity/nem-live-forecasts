## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6650` (`v3`: 825 · `v4`: 1516 · `v5`: 4309)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,630,434.49` vs AEMO Baseline `A$2,146,221.47` (**+484,213.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,580,769.96` vs AEMO Baseline `A$2,100,282.79` (**+480,487.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,748.39` vs AEMO Baseline `A$74,981.38` (**-9,232.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,657,444.14` (`955.9 MWh`) vs AEMO Baseline `A$2,183,981.39` (`923.4 MWh`) (**+473,462.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.52 | 8.93 | -22.5% |
| QLD1 | 10.53 | 7.86 | -25.4% |
| SA1 | 26.21 | 21.46 | -18.1% |
| TAS1 | 18.99 | 13.28 | -30.1% |
| VIC1 | 21.91 | 15.62 | -28.7% |
