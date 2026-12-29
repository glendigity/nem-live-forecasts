## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5765` (`v3`: 825 · `v4`: 1516 · `v5`: 3424)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,827.25` vs AEMO Baseline `A$1,944,567.01` (**+392,260.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,293,938.57` vs AEMO Baseline `A$1,904,343.56` (**+389,595.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,560.35` vs AEMO Baseline `A$65,174.06` (**-8,613.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,338,922.38` (`262.4 MWh`) vs AEMO Baseline `A$1,956,086.40` (`234.3 MWh`) (**+382,835.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.24 | -23.5% |
| QLD1 | 10.75 | 8.06 | -25.0% |
| SA1 | 27.57 | 22.29 | -19.2% |
| TAS1 | 20.06 | 13.77 | -31.4% |
| VIC1 | 23.73 | 17.05 | -28.2% |
