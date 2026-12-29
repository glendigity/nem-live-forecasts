## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5736` (`v3`: 825 · `v4`: 1516 · `v5`: 3395)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,995.72` vs AEMO Baseline `A$1,944,004.25` (**+392,991.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,294,206.02` vs AEMO Baseline `A$1,903,829.35` (**+390,376.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,397.42` vs AEMO Baseline `A$64,965.54` (**-8,568.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,333,393.26` (`249.7 MWh`) vs AEMO Baseline `A$1,952,265.57` (`253.6 MWh`) (**+381,127.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.24 | -23.7% |
| QLD1 | 10.77 | 8.08 | -25.0% |
| SA1 | 27.35 | 22.10 | -19.2% |
| TAS1 | 20.01 | 13.79 | -31.1% |
| VIC1 | 23.83 | 17.12 | -28.2% |
