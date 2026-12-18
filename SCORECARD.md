## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2530` (`v3`: 825 · `v4`: 1516 · `v5`: 189)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,054.80` vs AEMO Baseline `A$975,328.04` (**+202,726.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,657.03` vs AEMO Baseline `A$956,434.88` (**+203,222.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,689.06` vs AEMO Baseline `A$35,528.60` (**-4,839.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,184,658.70` (`332.2 MWh`) vs AEMO Baseline `A$974,824.87` (`440.4 MWh`) (**+209,833.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.29 | 11.26 | -30.9% |
| QLD1 | 14.27 | 10.45 | -26.8% |
| SA1 | 42.31 | 35.62 | -15.8% |
| TAS1 | 15.58 | 12.07 | -22.5% |
| VIC1 | 15.67 | 12.64 | -19.3% |
