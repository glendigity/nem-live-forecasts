## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6444` (`v3`: 825 · `v4`: 1516 · `v5`: 4103)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,558,829.98` vs AEMO Baseline `A$2,099,797.50` (**+459,032.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,510,760.16` vs AEMO Baseline `A$2,055,177.50` (**+455,582.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,880.50` vs AEMO Baseline `A$72,688.95` (**-8,808.45**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,597,312.00` (`786.7 MWh`) vs AEMO Baseline `A$2,152,472.38` (`816.3 MWh`) (**+444,839.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.68 | 9.04 | -22.6% |
| QLD1 | 10.70 | 7.98 | -25.4% |
| SA1 | 26.39 | 21.35 | -19.1% |
| TAS1 | 19.18 | 13.41 | -30.1% |
| VIC1 | 22.33 | 15.93 | -28.7% |
