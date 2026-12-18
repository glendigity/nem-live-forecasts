## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2501` (`v3`: 825 · `v4`: 1516 · `v5`: 160)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,582.93` vs AEMO Baseline `A$964,960.88` (**+213,622.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,310.16` vs AEMO Baseline `A$946,357.30` (**+213,952.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,294.20` vs AEMO Baseline `A$35,164.50` (**-4,870.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,181,187.30` (`216.9 MWh`) vs AEMO Baseline `A$964,400.74` (`186.0 MWh`) (**+216,786.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.33 | 11.25 | -31.1% |
| QLD1 | 14.31 | 10.51 | -26.5% |
| SA1 | 42.72 | 35.96 | -15.8% |
| TAS1 | 15.53 | 12.03 | -22.6% |
| VIC1 | 15.76 | 12.69 | -19.5% |
