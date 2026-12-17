## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2416` (`v3`: 825 · `v4`: 1516 · `v5`: 75)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,696.67` vs AEMO Baseline `A$946,802.50` (**+231,894.17**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,920.80` vs AEMO Baseline `A$928,740.59` (**+232,180.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,696.27` vs AEMO Baseline `A$34,522.65` (**-4,826.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,156,048.73` (`170.6 MWh`) vs AEMO Baseline `A$948,157.22` (`388.9 MWh`) (**+207,891.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.67 | 11.41 | -31.6% |
| QLD1 | 14.58 | 10.70 | -26.6% |
| SA1 | 43.70 | 36.77 | -15.9% |
| TAS1 | 15.72 | 12.13 | -22.9% |
| VIC1 | 15.98 | 12.86 | -19.5% |
