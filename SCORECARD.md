## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5930` (`v3`: 825 · `v4`: 1516 · `v5`: 3589)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,375,125.53` vs AEMO Baseline `A$1,964,891.34` (**+410,234.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,330,871.16` vs AEMO Baseline `A$1,923,586.91` (**+407,284.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,484.85` vs AEMO Baseline `A$68,226.18` (**-8,741.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,400,350.67` (`565.0 MWh`) vs AEMO Baseline `A$2,009,452.26` (`621.4 MWh`) (**+390,898.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.31 | -23.1% |
| QLD1 | 11.06 | 8.21 | -25.7% |
| SA1 | 26.98 | 21.82 | -19.1% |
| TAS1 | 19.92 | 13.67 | -31.4% |
| VIC1 | 23.30 | 16.74 | -28.2% |
