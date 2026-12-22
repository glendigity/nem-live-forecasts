## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3780` (`v3`: 825 · `v4`: 1516 · `v5`: 1439)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,833,672.61` vs AEMO Baseline `A$1,539,106.02` (**+294,566.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,804,875.23` vs AEMO Baseline `A$1,510,447.70` (**+294,427.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,389.80` vs AEMO Baseline `A$49,426.79` (**-6,036.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,811,470.96` (`35.7 MWh`) vs AEMO Baseline `A$1,528,966.90` (`107.1 MWh`) (**+282,504.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.92 | 10.11 | -27.4% |
| QLD1 | 11.94 | 8.87 | -25.7% |
| SA1 | 35.22 | 28.98 | -17.7% |
| TAS1 | 17.90 | 14.01 | -21.7% |
| VIC1 | 27.39 | 19.48 | -28.9% |
