## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5708` (`v3`: 825 · `v4`: 1516 · `v5`: 3367)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,338,148.30` vs AEMO Baseline `A$1,944,835.58` (**+393,312.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,295,468.21` vs AEMO Baseline `A$1,904,751.10` (**+390,717.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,273.46` vs AEMO Baseline `A$64,807.45` (**-8,533.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,323,741.47` (`265.3 MWh`) vs AEMO Baseline `A$1,943,362.21` (`284.8 MWh`) (**+380,379.25**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.15 | 9.27 | -23.7% |
| QLD1 | 10.80 | 8.10 | -25.0% |
| SA1 | 27.46 | 22.18 | -19.2% |
| TAS1 | 19.88 | 13.71 | -31.0% |
| VIC1 | 23.93 | 17.19 | -28.2% |
