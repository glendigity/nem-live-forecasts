## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4821` (`v3`: 825 · `v4`: 1516 · `v5`: 2480)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,941,621.09` vs AEMO Baseline `A$1,621,254.04` (**+320,367.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,906,788.58` vs AEMO Baseline `A$1,587,722.67` (**+319,065.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,097.66` vs AEMO Baseline `A$55,287.80` (**-6,190.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,993,692.07` (`931.0 MWh`) vs AEMO Baseline `A$1,670,889.63` (`812.0 MWh`) (**+322,802.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.79 | 9.57 | -25.1% |
| QLD1 | 10.81 | 8.09 | -25.2% |
| SA1 | 29.06 | 24.13 | -17.0% |
| TAS1 | 19.68 | 13.51 | -31.4% |
| VIC1 | 23.52 | 16.88 | -28.2% |
