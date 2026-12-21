## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3476` (`v3`: 825 · `v4`: 1516 · `v5`: 1135)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,495,267.67` vs AEMO Baseline `A$1,239,354.27` (**+255,913.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,469,955.17` vs AEMO Baseline `A$1,214,275.05` (**+255,680.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,665.67` vs AEMO Baseline `A$44,662.16` (**-5,996.49**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,501,941.43` (`350.7 MWh`) vs AEMO Baseline `A$1,255,168.40` (`395.5 MWh`) (**+246,773.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.56 | 10.51 | -27.8% |
| QLD1 | 12.56 | 9.28 | -26.1% |
| SA1 | 34.47 | 28.41 | -17.6% |
| TAS1 | 16.38 | 12.59 | -23.2% |
| VIC1 | 17.82 | 13.19 | -26.0% |
