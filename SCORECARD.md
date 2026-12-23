## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4053` (`v3`: 825 · `v4`: 1516 · `v5`: 1712)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,842,278.40` vs AEMO Baseline `A$1,545,327.30` (**+296,951.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,811,900.67` vs AEMO Baseline `A$1,515,220.36` (**+296,680.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,073.51` vs AEMO Baseline `A$51,179.40` (**-6,105.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,856,767.54` (`619.4 MWh`) vs AEMO Baseline `A$1,565,722.86` (`512.5 MWh`) (**+291,044.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.58 | 9.98 | -26.5% |
| QLD1 | 11.66 | 8.69 | -25.5% |
| SA1 | 33.22 | 27.43 | -17.4% |
| TAS1 | 19.15 | 13.77 | -28.1% |
| VIC1 | 25.88 | 18.54 | -28.4% |
