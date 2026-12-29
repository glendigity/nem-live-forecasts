## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5667` (`v3`: 825 · `v4`: 1516 · `v5`: 3326)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,198.86` vs AEMO Baseline `A$1,939,975.57` (**+395,223.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,591.26` vs AEMO Baseline `A$1,899,989.87` (**+392,601.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,103.25` vs AEMO Baseline `A$64,075.09` (**-7,971.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,328,744.64` (`327.2 MWh`) vs AEMO Baseline `A$1,947,578.92` (`355.5 MWh`) (**+381,165.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.21 | 9.30 | -23.8% |
| QLD1 | 10.82 | 8.11 | -25.0% |
| SA1 | 27.60 | 22.29 | -19.2% |
| TAS1 | 19.64 | 13.61 | -30.7% |
| VIC1 | 24.10 | 17.31 | -28.2% |
