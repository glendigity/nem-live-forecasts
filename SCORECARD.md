## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6000` (`v3`: 825 · `v4`: 1516 · `v5`: 3659)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,397,129.88` vs AEMO Baseline `A$1,982,179.02` (**+414,950.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,352,658.85` vs AEMO Baseline `A$1,940,692.51` (**+411,966.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,665.00` vs AEMO Baseline `A$69,472.74` (**-8,807.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,026.64` (`346.7 MWh`) vs AEMO Baseline `A$2,004,174.57` (`440.7 MWh`) (**+393,852.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.06 | 9.26 | -23.2% |
| QLD1 | 10.99 | 8.16 | -25.7% |
| SA1 | 26.78 | 21.64 | -19.2% |
| TAS1 | 19.79 | 13.58 | -31.4% |
| VIC1 | 23.14 | 16.62 | -28.2% |
