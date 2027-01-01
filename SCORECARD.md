## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6462` (`v3`: 825 · `v4`: 1516 · `v5`: 4121)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,563,273.17` vs AEMO Baseline `A$2,104,735.98` (**+458,537.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,515,136.68` vs AEMO Baseline `A$2,060,040.98` (**+455,095.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,945.23` vs AEMO Baseline `A$72,754.04` (**-8,808.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,597,380.90` (`714.4 MWh`) vs AEMO Baseline `A$2,152,430.72` (`734.9 MWh`) (**+444,950.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.67 | 9.02 | -22.6% |
| QLD1 | 10.68 | 7.97 | -25.4% |
| SA1 | 26.33 | 21.30 | -19.1% |
| TAS1 | 19.14 | 13.38 | -30.1% |
| VIC1 | 22.28 | 15.89 | -28.7% |
