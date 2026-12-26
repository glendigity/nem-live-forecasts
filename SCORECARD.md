## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4809` (`v3`: 825 · `v4`: 1516 · `v5`: 2468)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,940,968.67` vs AEMO Baseline `A$1,619,980.81` (**+320,987.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,906,144.49` vs AEMO Baseline `A$1,586,466.10` (**+319,678.39**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,073.02` vs AEMO Baseline `A$55,263.11` (**-6,190.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,990,633.47` (`940.1 MWh`) vs AEMO Baseline `A$1,668,829.33` (`830.0 MWh`) (**+321,804.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.80 | 9.58 | -25.1% |
| QLD1 | 10.82 | 8.09 | -25.2% |
| SA1 | 29.11 | 24.17 | -17.0% |
| TAS1 | 19.72 | 13.53 | -31.4% |
| VIC1 | 23.57 | 16.92 | -28.2% |
