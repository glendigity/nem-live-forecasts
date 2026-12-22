## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3768` (`v3`: 825 · `v4`: 1516 · `v5`: 1427)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,834,315.68` vs AEMO Baseline `A$1,540,594.74` (**+293,720.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,805,526.64` vs AEMO Baseline `A$1,511,981.85` (**+293,544.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,138.16` vs AEMO Baseline `A$49,173.85` (**-6,035.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,803,348.68` (`28.1 MWh`) vs AEMO Baseline `A$1,522,034.60` (`89.5 MWh`) (**+281,314.09**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.94 | 10.12 | -27.4% |
| QLD1 | 11.96 | 8.88 | -25.8% |
| SA1 | 35.32 | 29.06 | -17.7% |
| TAS1 | 17.93 | 14.04 | -21.7% |
| VIC1 | 27.45 | 19.53 | -28.9% |
