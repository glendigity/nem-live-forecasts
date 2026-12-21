## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3563` (`v3`: 825 · `v4`: 1516 · `v5`: 1222)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,510,585.86` vs AEMO Baseline `A$1,258,758.14` (**+251,827.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,484,807.11` vs AEMO Baseline `A$1,233,032.02` (**+251,775.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,935.39` vs AEMO Baseline `A$44,906.07` (**-5,970.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,519,948.58` (`329.9 MWh`) vs AEMO Baseline `A$1,270,635.94` (`262.4 MWh`) (**+249,312.64**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.40 | 10.33 | -28.3% |
| QLD1 | 12.32 | 9.11 | -26.0% |
| SA1 | 33.84 | 27.86 | -17.7% |
| TAS1 | 16.25 | 12.49 | -23.1% |
| VIC1 | 17.71 | 13.07 | -26.2% |
