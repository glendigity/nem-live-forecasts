## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6574` (`v3`: 825 · `v4`: 1516 · `v5`: 4233)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,614,375.14` vs AEMO Baseline `A$2,140,006.18` (**+474,368.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,565,214.31` vs AEMO Baseline `A$2,094,561.13` (**+470,653.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,094.71` vs AEMO Baseline `A$74,575.03` (**-9,480.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,630,390.74` (`558.4 MWh`) vs AEMO Baseline `A$2,169,008.16` (`468.3 MWh`) (**+461,382.58**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.58 | 8.95 | -22.7% |
| QLD1 | 10.57 | 7.88 | -25.5% |
| SA1 | 26.04 | 21.08 | -19.0% |
| TAS1 | 18.93 | 13.25 | -30.0% |
| VIC1 | 22.03 | 15.70 | -28.8% |
