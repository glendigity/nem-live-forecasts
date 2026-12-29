## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5771` (`v3`: 825 · `v4`: 1516 · `v5`: 3430)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,609.64` vs AEMO Baseline `A$1,943,876.18` (**+391,733.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,685.32` vs AEMO Baseline `A$1,903,636.06` (**+389,049.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,587.29` vs AEMO Baseline `A$65,215.81` (**-8,628.51**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,337,006.03` (`276.8 MWh`) vs AEMO Baseline `A$1,953,635.56` (`233.0 MWh`) (**+383,370.46**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.24 | -23.5% |
| QLD1 | 10.74 | 8.06 | -25.0% |
| SA1 | 27.55 | 22.27 | -19.2% |
| TAS1 | 20.07 | 13.76 | -31.4% |
| VIC1 | 23.71 | 17.03 | -28.2% |
