## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6603` (`v3`: 825 · `v4`: 1516 · `v5`: 4262)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,618,967.79` vs AEMO Baseline `A$2,144,480.89` (**+474,486.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,569,756.69` vs AEMO Baseline `A$2,098,910.35` (**+470,846.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,226.44` vs AEMO Baseline `A$74,666.66` (**-9,440.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,634,983.13` (`604.8 MWh`) vs AEMO Baseline `A$2,173,577.01` (`584.0 MWh`) (**+461,406.13**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.54 | 8.93 | -22.6% |
| QLD1 | 10.53 | 7.85 | -25.4% |
| SA1 | 26.02 | 21.09 | -19.0% |
| TAS1 | 18.95 | 13.24 | -30.1% |
| VIC1 | 21.98 | 15.64 | -28.8% |
