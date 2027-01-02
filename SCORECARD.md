## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6624` (`v3`: 825 · `v4`: 1516 · `v5`: 4283)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,623,936.71` vs AEMO Baseline `A$2,147,445.97` (**+476,490.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,574,575.61` vs AEMO Baseline `A$2,101,782.29` (**+472,793.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,339.00` vs AEMO Baseline `A$74,766.36` (**-9,427.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,639,914.61` (`743.1 MWh`) vs AEMO Baseline `A$2,176,548.65` (`669.8 MWh`) (**+463,365.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.51 | 8.91 | -22.6% |
| QLD1 | 10.50 | 7.83 | -25.4% |
| SA1 | 26.17 | 21.35 | -18.4% |
| TAS1 | 18.99 | 13.27 | -30.1% |
| VIC1 | 21.96 | 15.64 | -28.8% |
