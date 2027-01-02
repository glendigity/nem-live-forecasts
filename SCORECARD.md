## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6609` (`v3`: 825 · `v4`: 1516 · `v5`: 4268)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,620,506.17` vs AEMO Baseline `A$2,145,434.01` (**+475,072.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,571,253.41` vs AEMO Baseline `A$2,099,838.47` (**+471,414.94**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,237.79` vs AEMO Baseline `A$74,678.17` (**-9,440.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,636,491.20` (`643.2 MWh`) vs AEMO Baseline `A$2,174,516.64` (`607.0 MWh`) (**+461,974.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.53 | 8.92 | -22.6% |
| QLD1 | 10.52 | 7.84 | -25.4% |
| SA1 | 26.02 | 21.10 | -18.9% |
| TAS1 | 18.96 | 13.25 | -30.2% |
| VIC1 | 21.96 | 15.63 | -28.8% |
