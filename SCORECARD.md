## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6242` (`v3`: 825 · `v4`: 1516 · `v5`: 3901)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,464,931.37` vs AEMO Baseline `A$2,043,489.53` (**+421,441.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,418,744.46` vs AEMO Baseline `A$2,000,262.66` (**+418,481.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,556.82` vs AEMO Baseline `A$71,415.83` (**-8,859.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,507,221.93` (`772.7 MWh`) vs AEMO Baseline `A$2,104,789.71` (`852.9 MWh`) (**+402,432.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.16 | -22.7% |
| QLD1 | 10.88 | 8.10 | -25.6% |
| SA1 | 26.45 | 21.50 | -18.7% |
| TAS1 | 19.43 | 13.51 | -30.5% |
| VIC1 | 22.58 | 16.23 | -28.1% |
