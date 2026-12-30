## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5942` (`v3`: 825 · `v4`: 1516 · `v5`: 3601)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,384,144.32` vs AEMO Baseline `A$1,969,781.83` (**+414,362.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,339,814.95` vs AEMO Baseline `A$1,928,435.74` (**+411,379.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,698.91` vs AEMO Baseline `A$68,442.99` (**-8,744.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,327.41` (`483.6 MWh`) vs AEMO Baseline `A$2,006,379.38` (`576.3 MWh`) (**+391,948.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.10 | 9.30 | -23.1% |
| QLD1 | 11.05 | 8.20 | -25.7% |
| SA1 | 26.96 | 21.80 | -19.1% |
| TAS1 | 19.90 | 13.66 | -31.4% |
| VIC1 | 23.28 | 16.72 | -28.2% |
