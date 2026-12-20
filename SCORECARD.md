## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3077` (`v3`: 825 · `v4`: 1516 · `v5`: 736)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,750.78` vs AEMO Baseline `A$1,077,241.76` (**+226,509.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,798.17` vs AEMO Baseline `A$1,055,061.24` (**+226,736.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,814.13` vs AEMO Baseline `A$38,975.62` (**-5,161.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,317,197.16` (`336.2 MWh`) vs AEMO Baseline `A$1,089,543.04` (`427.8 MWh`) (**+227,654.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.23 | 10.85 | -28.8% |
| QLD1 | 13.16 | 9.74 | -25.9% |
| SA1 | 36.14 | 30.54 | -15.5% |
| TAS1 | 14.61 | 11.51 | -21.2% |
| VIC1 | 15.15 | 12.21 | -19.4% |
