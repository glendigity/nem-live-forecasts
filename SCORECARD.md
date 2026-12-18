## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2706` (`v3`: 825 · `v4`: 1516 · `v5`: 365)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,243,311.19` vs AEMO Baseline `A$1,018,819.11` (**+224,492.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,223,616.15` vs AEMO Baseline `A$998,913.37` (**+224,702.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,520.49` vs AEMO Baseline `A$36,511.63` (**-4,991.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,220,013.92` (`58.8 MWh`) vs AEMO Baseline `A$1,002,082.53` (`78.4 MWh`) (**+217,931.39**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.18 | 11.23 | -30.6% |
| QLD1 | 14.16 | 10.35 | -26.9% |
| SA1 | 40.17 | 33.73 | -16.0% |
| TAS1 | 15.26 | 11.94 | -21.8% |
| VIC1 | 15.54 | 12.53 | -19.4% |
