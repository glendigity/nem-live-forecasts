## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3907` (`v3`: 825 · `v4`: 1516 · `v5`: 1566)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,821,566.30` vs AEMO Baseline `A$1,536,345.39` (**+285,220.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,791,899.12` vs AEMO Baseline `A$1,507,048.51` (**+284,850.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,519.92` vs AEMO Baseline `A$50,595.46` (**-6,075.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,847,250.52` (`583.0 MWh`) vs AEMO Baseline `A$1,557,513.00` (`300.8 MWh`) (**+289,737.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.72 | 10.02 | -26.9% |
| QLD1 | 11.77 | 8.75 | -25.7% |
| SA1 | 34.24 | 28.23 | -17.5% |
| TAS1 | 17.76 | 13.86 | -21.9% |
| VIC1 | 26.69 | 19.04 | -28.7% |
