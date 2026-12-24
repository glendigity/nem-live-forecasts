## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4399` (`v3`: 825 · `v4`: 1516 · `v5`: 2058)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,892,129.64` vs AEMO Baseline `A$1,584,054.61` (**+308,075.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,859,633.24` vs AEMO Baseline `A$1,552,430.60` (**+307,202.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,730.41` vs AEMO Baseline `A$52,854.88` (**-6,124.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,906,337.46` (`309.4 MWh`) vs AEMO Baseline `A$1,605,257.29` (`307.6 MWh`) (**+301,080.17**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.19 | 9.77 | -26.0% |
| QLD1 | 11.39 | 8.46 | -25.7% |
| SA1 | 31.30 | 25.92 | -17.2% |
| TAS1 | 19.15 | 13.64 | -28.8% |
| VIC1 | 24.69 | 17.75 | -28.1% |
