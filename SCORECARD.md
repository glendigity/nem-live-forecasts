## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6527` (`v3`: 825 · `v4`: 1516 · `v5`: 4186)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,594,573.71` vs AEMO Baseline `A$2,122,701.62` (**+471,872.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,545,989.91` vs AEMO Baseline `A$2,077,748.29` (**+468,241.63**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,891.07` vs AEMO Baseline `A$74,372.45` (**-9,481.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,596,504.85` (`229.2 MWh`) vs AEMO Baseline `A$2,151,668.74` (`454.7 MWh`) (**+444,836.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.60 | 8.97 | -22.7% |
| QLD1 | 10.62 | 7.92 | -25.4% |
| SA1 | 26.12 | 21.13 | -19.1% |
| TAS1 | 19.02 | 13.30 | -30.1% |
| VIC1 | 22.14 | 15.79 | -28.7% |
