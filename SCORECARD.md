## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3411` (`v3`: 825 · `v4`: 1516 · `v5`: 1070)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,371,842.56` vs AEMO Baseline `A$1,098,824.83` (**+273,017.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,347,071.46` vs AEMO Baseline `A$1,074,284.58` (**+272,786.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,417.82` vs AEMO Baseline `A$44,279.62` (**-5,861.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,435,951.49` (`805.6 MWh`) vs AEMO Baseline `A$1,160,573.16` (`762.7 MWh`) (**+275,378.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.67 | 10.61 | -27.7% |
| QLD1 | 12.72 | 9.38 | -26.3% |
| SA1 | 34.69 | 28.62 | -17.5% |
| TAS1 | 15.04 | 11.64 | -22.6% |
| VIC1 | 15.97 | 12.31 | -22.9% |
