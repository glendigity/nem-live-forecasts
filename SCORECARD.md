## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5977` (`v3`: 825 · `v4`: 1516 · `v5`: 3636)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,392,065.18` vs AEMO Baseline `A$1,968,864.08` (**+423,201.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,347,644.14` vs AEMO Baseline `A$1,927,509.65` (**+420,134.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,282.30` vs AEMO Baseline `A$69,106.86` (**-8,824.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,458.92` (`400.9 MWh`) vs AEMO Baseline `A$2,007,018.58` (`583.9 MWh`) (**+391,440.34**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.07 | 9.27 | -23.2% |
| QLD1 | 11.01 | 8.17 | -25.7% |
| SA1 | 26.84 | 21.70 | -19.1% |
| TAS1 | 19.83 | 13.61 | -31.4% |
| VIC1 | 23.19 | 16.66 | -28.2% |
