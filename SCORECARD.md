## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6214` (`v3`: 825 · `v4`: 1516 · `v5`: 3873)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,459,428.56` vs AEMO Baseline `A$2,043,489.53` (**+415,939.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,413,308.32` vs AEMO Baseline `A$2,000,262.66` (**+413,045.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,988.39` vs AEMO Baseline `A$70,846.20` (**-8,857.82**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,507,209.01` (`845.0 MWh`) vs AEMO Baseline `A$2,103,829.49` (`852.9 MWh`) (**+403,379.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.88 | 9.19 | -22.7% |
| QLD1 | 10.91 | 8.12 | -25.5% |
| SA1 | 26.53 | 21.58 | -18.7% |
| TAS1 | 19.49 | 13.55 | -30.5% |
| VIC1 | 22.65 | 16.28 | -28.1% |
