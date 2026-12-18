## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2682` (`v3`: 825 · `v4`: 1516 · `v5`: 341)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,782.09` vs AEMO Baseline `A$1,013,106.79` (**+229,675.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,223,117.88` vs AEMO Baseline `A$993,275.86` (**+229,842.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,495.80` vs AEMO Baseline `A$36,467.92` (**-4,972.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,215,184.48` (`58.8 MWh`) vs AEMO Baseline `A$998,643.14` (`159.6 MWh`) (**+216,541.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.25 | 11.30 | -30.4% |
| QLD1 | 14.27 | 10.42 | -27.0% |
| SA1 | 40.48 | 33.95 | -16.1% |
| TAS1 | 15.35 | 11.97 | -22.0% |
| VIC1 | 15.54 | 12.52 | -19.4% |
