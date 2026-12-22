## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3721` (`v3`: 825 · `v4`: 1516 · `v5`: 1380)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,779,480.77` vs AEMO Baseline `A$1,478,604.11` (**+300,876.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,751,174.87` vs AEMO Baseline `A$1,450,523.30` (**+300,651.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,715.49` vs AEMO Baseline `A$48,716.02` (**-6,000.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,784,448.53` (`435.0 MWh`) vs AEMO Baseline `A$1,503,640.87` (`566.3 MWh`) (**+280,807.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.04 | 10.18 | -27.5% |
| QLD1 | 12.02 | 8.92 | -25.8% |
| SA1 | 35.51 | 29.20 | -17.8% |
| TAS1 | 17.99 | 14.03 | -22.0% |
| VIC1 | 27.59 | 19.51 | -29.3% |
