## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4249` (`v3`: 825 · `v4`: 1516 · `v5`: 1908)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,872,470.54` vs AEMO Baseline `A$1,575,416.04` (**+297,054.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,840,692.28` vs AEMO Baseline `A$1,544,491.04` (**+296,201.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,197.68` vs AEMO Baseline `A$52,348.04` (**-6,150.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,890,704.64` (`784.4 MWh`) vs AEMO Baseline `A$1,586,305.12` (`566.1 MWh`) (**+304,399.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.45 | 9.93 | -26.2% |
| QLD1 | 11.58 | 8.60 | -25.7% |
| SA1 | 32.19 | 26.65 | -17.2% |
| TAS1 | 19.48 | 13.83 | -29.0% |
| VIC1 | 25.22 | 18.11 | -28.2% |
