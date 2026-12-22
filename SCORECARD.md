## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3602` (`v3`: 825 · `v4`: 1516 · `v5`: 1261)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,514,746.65` vs AEMO Baseline `A$1,267,334.66` (**+247,411.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,488,503.74` vs AEMO Baseline `A$1,241,198.13` (**+247,305.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,234.34` vs AEMO Baseline `A$45,192.95` (**-5,958.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,531,788.96` (`528.8 MWh`) vs AEMO Baseline `A$1,279,529.71` (`352.3 MWh`) (**+252,259.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.32 | 10.29 | -28.1% |
| QLD1 | 12.23 | 9.06 | -25.9% |
| SA1 | 33.57 | 27.65 | -17.6% |
| TAS1 | 16.49 | 12.68 | -23.2% |
| VIC1 | 18.33 | 13.29 | -27.5% |
