## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5948` (`v3`: 825 · `v4`: 1516 · `v5`: 3607)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,386,058.48` vs AEMO Baseline `A$1,968,864.08` (**+417,194.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,341,695.78` vs AEMO Baseline `A$1,927,509.65` (**+414,186.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,846.54` vs AEMO Baseline `A$68,600.34` (**-8,753.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,086.45` (`464.2 MWh`) vs AEMO Baseline `A$2,007,089.21` (`583.9 MWh`) (**+390,997.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.09 | 9.30 | -23.1% |
| QLD1 | 11.04 | 8.20 | -25.8% |
| SA1 | 26.94 | 21.78 | -19.2% |
| TAS1 | 19.90 | 13.65 | -31.4% |
| VIC1 | 23.27 | 16.71 | -28.2% |
