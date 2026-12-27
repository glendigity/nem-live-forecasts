## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5025` (`v3`: 825 · `v4`: 1516 · `v5`: 2684)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,023,789.49` vs AEMO Baseline `A$1,676,715.93` (**+347,073.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,986,864.76` vs AEMO Baseline `A$1,641,606.22` (**+345,258.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,045.11` vs AEMO Baseline `A$56,493.82` (**-6,448.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,053,903.27` (`925.2 MWh`) vs AEMO Baseline `A$1,711,834.37` (`819.4 MWh`) (**+342,068.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.53 | 9.47 | -24.5% |
| QLD1 | 10.61 | 7.98 | -24.8% |
| SA1 | 28.21 | 23.40 | -17.1% |
| TAS1 | 19.17 | 13.28 | -30.7% |
| VIC1 | 22.82 | 16.43 | -28.0% |
