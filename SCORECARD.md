## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6076` (`v3`: 825 · `v4`: 1516 · `v5`: 3735)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,414,159.10` vs AEMO Baseline `A$2,020,443.64` (**+393,715.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,368,819.56` vs AEMO Baseline `A$1,978,046.26` (**+390,773.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,165.86` vs AEMO Baseline `A$69,981.01` (**-8,815.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,437,551.98` (`526.5 MWh`) vs AEMO Baseline `A$2,044,412.92` (`389.1 MWh`) (**+393,139.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.99 | 9.22 | -23.1% |
| QLD1 | 10.93 | 8.13 | -25.7% |
| SA1 | 26.71 | 21.60 | -19.2% |
| TAS1 | 19.77 | 13.67 | -30.9% |
| VIC1 | 23.00 | 16.52 | -28.2% |
