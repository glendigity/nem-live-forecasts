## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3586` (`v3`: 825 · `v4`: 1516 · `v5`: 1245)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,509,898.11` vs AEMO Baseline `A$1,262,071.90` (**+247,826.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,483,821.87` vs AEMO Baseline `A$1,236,127.03` (**+247,694.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,127.43` vs AEMO Baseline `A$45,088.22` (**-5,960.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,523,566.25` (`492.2 MWh`) vs AEMO Baseline `A$1,273,227.48` (`309.4 MWh`) (**+250,338.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.35 | 10.30 | -28.2% |
| QLD1 | 12.27 | 9.09 | -25.9% |
| SA1 | 33.67 | 27.74 | -17.6% |
| TAS1 | 16.34 | 12.57 | -23.0% |
| VIC1 | 18.01 | 13.16 | -26.9% |
