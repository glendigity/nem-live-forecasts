## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3336` (`v3`: 825 · `v4`: 1516 · `v5`: 995)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,650.58` vs AEMO Baseline `A$1,132,291.11` (**+253,359.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,361,809.16` vs AEMO Baseline `A$1,108,608.33` (**+253,200.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,173.58` vs AEMO Baseline `A$42,982.78` (**-5,809.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,398,103.35` (`333.1 MWh`) vs AEMO Baseline `A$1,150,149.52` (`260.6 MWh`) (**+247,953.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.82 | 10.64 | -28.2% |
| QLD1 | 12.67 | 9.39 | -25.9% |
| SA1 | 34.29 | 28.84 | -15.9% |
| TAS1 | 14.82 | 11.55 | -22.0% |
| VIC1 | 15.72 | 12.09 | -23.1% |
