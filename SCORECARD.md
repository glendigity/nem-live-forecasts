## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3113` (`v3`: 825 · `v4`: 1516 · `v5`: 772)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,314,319.16` vs AEMO Baseline `A$1,082,626.09` (**+231,693.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,291,777.06` vs AEMO Baseline `A$1,059,993.34` (**+231,783.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$34,206.37` vs AEMO Baseline `A$39,356.65` (**-5,150.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,339,690.35` (`863.0 MWh`) vs AEMO Baseline `A$1,103,603.77` (`694.2 MWh`) (**+236,086.57**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.18 | 10.84 | -28.6% |
| QLD1 | 13.11 | 9.72 | -25.9% |
| SA1 | 35.86 | 30.32 | -15.5% |
| TAS1 | 15.26 | 11.87 | -22.2% |
| VIC1 | 16.30 | 12.57 | -22.9% |
