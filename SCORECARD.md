## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4467` (`v3`: 825 · `v4`: 1516 · `v5`: 2126)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,609.19` vs AEMO Baseline `A$1,595,198.15` (**+310,411.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,822.10` vs AEMO Baseline `A$1,563,380.99` (**+309,441.10**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,210.43` vs AEMO Baseline `A$53,336.43` (**-6,126.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,921,653.63` (`577.4 MWh`) vs AEMO Baseline `A$1,616,767.32` (`485.7 MWh`) (**+304,886.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.16 | 9.80 | -25.5% |
| QLD1 | 11.22 | 8.37 | -25.4% |
| SA1 | 30.95 | 25.68 | -17.1% |
| TAS1 | 19.47 | 13.76 | -29.4% |
| VIC1 | 24.82 | 17.79 | -28.3% |
