## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4947` (`v3`: 825 · `v4`: 1516 · `v5`: 2606)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,019,825.51` vs AEMO Baseline `A$1,676,071.99` (**+343,753.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,984,020.46` vs AEMO Baseline `A$1,641,810.81` (**+342,209.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,446.36` vs AEMO Baseline `A$55,843.16` (**-6,396.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,030,601.85` (`43.4 MWh`) vs AEMO Baseline `A$1,695,233.18` (`154.1 MWh`) (**+335,368.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.63 | 9.48 | -25.0% |
| QLD1 | 10.70 | 7.99 | -25.3% |
| SA1 | 28.57 | 23.70 | -17.1% |
| TAS1 | 19.35 | 13.31 | -31.2% |
| VIC1 | 23.12 | 16.61 | -28.1% |
