## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6450` (`v3`: 825 · `v4`: 1516 · `v5`: 4109)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,561,009.15` vs AEMO Baseline `A$2,102,544.29` (**+458,464.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,512,905.99` vs AEMO Baseline `A$2,057,882.62` (**+455,023.37**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,903.66` vs AEMO Baseline `A$72,712.10` (**-8,808.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,596,377.48` (`750.5 MWh`) vs AEMO Baseline `A$2,151,666.88` (`771.1 MWh`) (**+444,710.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.68 | 9.03 | -22.6% |
| QLD1 | 10.69 | 7.98 | -25.4% |
| SA1 | 26.37 | 21.33 | -19.1% |
| TAS1 | 19.17 | 13.40 | -30.1% |
| VIC1 | 22.31 | 15.91 | -28.7% |
