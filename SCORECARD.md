## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6248` (`v3`: 825 · `v4`: 1516 · `v5`: 3907)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,470,588.97` vs AEMO Baseline `A$2,043,489.53` (**+427,099.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,424,335.40` vs AEMO Baseline `A$2,000,262.66` (**+424,072.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,598.09` vs AEMO Baseline `A$71,539.63` (**-8,941.55**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,506,132.93` (`700.4 MWh`) vs AEMO Baseline `A$2,105,372.14` (`852.9 MWh`) (**+400,760.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.16 | -22.7% |
| QLD1 | 10.88 | 8.10 | -25.6% |
| SA1 | 26.44 | 21.49 | -18.7% |
| TAS1 | 19.43 | 13.51 | -30.5% |
| VIC1 | 22.57 | 16.22 | -28.1% |
