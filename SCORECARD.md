## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2718` (`v3`: 825 · `v4`: 1516 · `v5`: 377)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,244,653.87` vs AEMO Baseline `A$1,020,533.37` (**+224,120.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,224,943.41` vs AEMO Baseline `A$1,000,605.98` (**+224,337.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,550.47` vs AEMO Baseline `A$36,536.97` (**-4,986.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,219,483.64` (`42.0 MWh`) vs AEMO Baseline `A$1,001,476.92` (`54.9 MWh`) (**+218,006.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.15 | 11.20 | -30.6% |
| QLD1 | 14.12 | 10.32 | -26.9% |
| SA1 | 40.02 | 33.64 | -15.9% |
| TAS1 | 15.21 | 11.92 | -21.6% |
| VIC1 | 15.57 | 12.59 | -19.2% |
