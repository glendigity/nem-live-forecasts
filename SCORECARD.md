## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3009` (`v3`: 825 · `v4`: 1516 · `v5`: 668)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,306,262.64` vs AEMO Baseline `A$1,074,409.48` (**+231,853.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,284,583.77` vs AEMO Baseline `A$1,052,569.42` (**+232,014.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,403.54` vs AEMO Baseline `A$38,553.94` (**-5,150.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,316,589.13` (`148.2 MWh`) vs AEMO Baseline `A$1,089,379.34` (`247.7 MWh`) (**+227,209.78**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.43 | 10.93 | -29.2% |
| QLD1 | 13.32 | 9.85 | -26.0% |
| SA1 | 36.91 | 31.13 | -15.7% |
| TAS1 | 14.63 | 11.62 | -20.6% |
| VIC1 | 15.13 | 12.30 | -18.7% |
