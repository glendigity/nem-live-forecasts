## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5855` (`v3`: 825 · `v4`: 1516 · `v5`: 3514)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,320,637.00` vs AEMO Baseline `A$1,935,352.04` (**+385,284.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,276,997.98` vs AEMO Baseline `A$1,894,560.45` (**+382,437.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,296.55` vs AEMO Baseline `A$66,895.97` (**-8,599.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,354,854.03` (`771.0 MWh`) vs AEMO Baseline `A$1,962,397.64` (`674.5 MWh`) (**+392,456.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.31 | -22.7% |
| QLD1 | 10.88 | 8.09 | -25.7% |
| SA1 | 27.19 | 21.99 | -19.1% |
| TAS1 | 20.01 | 13.70 | -31.6% |
| VIC1 | 23.47 | 16.85 | -28.2% |
