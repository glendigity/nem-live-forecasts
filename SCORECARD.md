## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4088` (`v3`: 825 · `v4`: 1516 · `v5`: 1747)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,856,082.34` vs AEMO Baseline `A$1,555,890.77` (**+300,191.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,825,510.00` vs AEMO Baseline `A$1,525,658.83` (**+299,851.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,204.50` vs AEMO Baseline `A$51,311.24` (**-6,106.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,853,396.11` (`447.7 MWh`) vs AEMO Baseline `A$1,563,849.50` (`377.0 MWh`) (**+289,546.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.50 | 9.91 | -26.6% |
| QLD1 | 11.59 | 8.63 | -25.5% |
| SA1 | 32.97 | 27.24 | -17.4% |
| TAS1 | 19.47 | 13.79 | -29.2% |
| VIC1 | 25.67 | 18.40 | -28.3% |
