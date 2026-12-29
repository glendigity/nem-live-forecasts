## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5601` (`v3`: 825 · `v4`: 1516 · `v5`: 3260)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,282,102.57` vs AEMO Baseline `A$1,892,757.59` (**+389,344.98**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,240,321.41` vs AEMO Baseline `A$1,853,527.03` (**+386,794.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,316.32` vs AEMO Baseline `A$63,110.36` (**-7,794.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,292,455.50` (`571.9 MWh`) vs AEMO Baseline `A$1,916,953.96` (`651.7 MWh`) (**+375,501.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.21 | 9.31 | -23.8% |
| QLD1 | 10.69 | 8.00 | -25.2% |
| SA1 | 27.75 | 22.41 | -19.2% |
| TAS1 | 19.52 | 13.56 | -30.5% |
| VIC1 | 23.84 | 17.31 | -27.4% |
