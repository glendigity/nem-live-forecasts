## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2819` (`v3`: 825 · `v4`: 1516 · `v5`: 478)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,264,310.20` vs AEMO Baseline `A$1,040,386.52` (**+223,923.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,244,057.81` vs AEMO Baseline `A$1,019,809.46` (**+224,248.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,460.90` vs AEMO Baseline `A$37,369.85` (**-4,908.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,270,484.16` (`391.2 MWh`) vs AEMO Baseline `A$1,051,897.60` (`421.0 MWh`) (**+218,586.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.94 | 11.21 | -29.7% |
| QLD1 | 13.84 | 10.15 | -26.6% |
| SA1 | 38.96 | 32.86 | -15.7% |
| TAS1 | 15.00 | 11.94 | -20.4% |
| VIC1 | 15.36 | 12.59 | -18.0% |
