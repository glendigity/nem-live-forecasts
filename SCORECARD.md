## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6318` (`v3`: 825 · `v4`: 1516 · `v5`: 3977)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,533,030.91` vs AEMO Baseline `A$2,091,088.06` (**+441,942.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,485,721.64` vs AEMO Baseline `A$2,047,004.34` (**+438,717.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,031.45` vs AEMO Baseline `A$71,910.90` (**-8,879.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,548,753.09` (`503.5 MWh`) vs AEMO Baseline `A$2,118,915.24` (`505.8 MWh`) (**+429,837.85**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.82 | 9.14 | -22.7% |
| QLD1 | 10.83 | 8.06 | -25.6% |
| SA1 | 26.41 | 21.37 | -19.1% |
| TAS1 | 19.36 | 13.50 | -30.2% |
| VIC1 | 22.42 | 16.11 | -28.2% |
