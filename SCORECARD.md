## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3580` (`v3`: 825 · `v4`: 1516 · `v5`: 1239)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,511,052.64` vs AEMO Baseline `A$1,260,994.71` (**+250,057.93**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,485,068.06` vs AEMO Baseline `A$1,235,119.85` (**+249,948.22**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,096.58` vs AEMO Baseline `A$45,058.81` (**-5,962.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,524,689.16` (`441.1 MWh`) vs AEMO Baseline `A$1,274,399.66` (`301.7 MWh`) (**+250,289.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.36 | 10.30 | -28.3% |
| QLD1 | 12.28 | 9.09 | -25.9% |
| SA1 | 33.70 | 27.74 | -17.7% |
| TAS1 | 16.32 | 12.56 | -23.0% |
| VIC1 | 17.99 | 13.15 | -26.9% |
