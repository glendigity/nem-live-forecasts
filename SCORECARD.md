## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5843` (`v3`: 825 · `v4`: 1516 · `v5`: 3502)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,317,321.08` vs AEMO Baseline `A$1,937,347.33` (**+379,973.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,273,911.74` vs AEMO Baseline `A$1,896,740.54` (**+377,171.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,162.00` vs AEMO Baseline `A$66,748.73` (**-8,586.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,347,350.98` (`642.9 MWh`) vs AEMO Baseline `A$1,961,369.67` (`537.6 MWh`) (**+385,981.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.27 | -22.9% |
| QLD1 | 10.78 | 8.06 | -25.2% |
| SA1 | 27.24 | 22.03 | -19.1% |
| TAS1 | 20.00 | 13.66 | -31.7% |
| VIC1 | 23.50 | 16.88 | -28.2% |
