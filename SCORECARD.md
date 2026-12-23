## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3895` (`v3`: 825 · `v4`: 1516 · `v5`: 1554)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,821,475.30` vs AEMO Baseline `A$1,536,329.30` (**+285,146.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,791,849.79` vs AEMO Baseline `A$1,507,090.76` (**+284,759.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,463.26` vs AEMO Baseline `A$50,538.57` (**-6,075.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,843,257.16` (`561.3 MWh`) vs AEMO Baseline `A$1,554,529.42` (`280.4 MWh`) (**+288,727.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.70 | 9.99 | -27.1% |
| QLD1 | 11.78 | 8.75 | -25.7% |
| SA1 | 34.34 | 28.32 | -17.6% |
| TAS1 | 17.78 | 13.90 | -21.8% |
| VIC1 | 26.76 | 19.09 | -28.7% |
