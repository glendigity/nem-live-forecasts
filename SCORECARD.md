## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5972` (`v3`: 825 · `v4`: 1516 · `v5`: 3631)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,391,255.62` vs AEMO Baseline `A$1,968,864.08` (**+422,391.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,346,842.92` vs AEMO Baseline `A$1,927,509.65` (**+419,333.27**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,188.89` vs AEMO Baseline `A$68,994.09` (**-8,805.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,892.34` (`410.0 MWh`) vs AEMO Baseline `A$2,005,219.22` (`583.9 MWh`) (**+393,673.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.28 | -23.2% |
| QLD1 | 11.01 | 8.18 | -25.7% |
| SA1 | 26.86 | 21.72 | -19.1% |
| TAS1 | 19.84 | 13.62 | -31.4% |
| VIC1 | 23.20 | 16.67 | -28.2% |
