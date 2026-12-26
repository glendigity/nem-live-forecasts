## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4718` (`v3`: 825 · `v4`: 1516 · `v5`: 2377)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,933,787.05` vs AEMO Baseline `A$1,612,715.28` (**+321,071.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,899,794.74` vs AEMO Baseline `A$1,579,956.46` (**+319,838.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,422.70` vs AEMO Baseline `A$54,564.65` (**-6,141.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,948,217.43` (`490.8 MWh`) vs AEMO Baseline `A$1,634,521.10` (`450.9 MWh`) (**+313,696.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.87 | 9.63 | -25.2% |
| QLD1 | 10.88 | 8.12 | -25.4% |
| SA1 | 29.54 | 24.52 | -17.0% |
| TAS1 | 19.48 | 13.57 | -30.3% |
| VIC1 | 23.87 | 17.12 | -28.3% |
