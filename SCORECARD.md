## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4747` (`v3`: 825 · `v4`: 1516 · `v5`: 2406)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,935,716.08` vs AEMO Baseline `A$1,614,674.08` (**+321,042.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,901,455.63` vs AEMO Baseline `A$1,581,685.85` (**+319,769.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,633.32` vs AEMO Baseline `A$54,816.21` (**-6,182.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,953,736.50` (`687.9 MWh`) vs AEMO Baseline `A$1,640,149.60` (`645.6 MWh`) (**+313,586.90**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.80 | 9.58 | -25.2% |
| QLD1 | 10.82 | 8.08 | -25.3% |
| SA1 | 29.37 | 24.38 | -17.0% |
| TAS1 | 19.67 | 13.53 | -31.2% |
| VIC1 | 23.74 | 17.03 | -28.3% |
