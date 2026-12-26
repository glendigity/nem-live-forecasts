## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4785` (`v3`: 825 · `v4`: 1516 · `v5`: 2444)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,938,597.27` vs AEMO Baseline `A$1,619,114.90` (**+319,482.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,903,825.05` vs AEMO Baseline `A$1,585,641.86` (**+318,183.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,033.00` vs AEMO Baseline `A$55,208.66` (**-6,175.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,983,804.26` (`975.8 MWh`) vs AEMO Baseline `A$1,665,698.88` (`841.8 MWh`) (**+318,105.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.82 | 9.61 | -25.1% |
| QLD1 | 10.85 | 8.11 | -25.3% |
| SA1 | 29.21 | 24.26 | -17.0% |
| TAS1 | 19.77 | 13.57 | -31.4% |
| VIC1 | 23.62 | 16.96 | -28.2% |
