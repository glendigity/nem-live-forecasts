## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3388` (`v3`: 825 · `v4`: 1516 · `v5`: 1047)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,352,769.48` vs AEMO Baseline `A$1,092,745.07` (**+260,024.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,328,190.05` vs AEMO Baseline `A$1,068,338.15` (**+259,851.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,277.13` vs AEMO Baseline `A$44,091.61` (**-5,814.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,410,951.18` (`929.9 MWh`) vs AEMO Baseline `A$1,140,305.35` (`790.3 MWh`) (**+270,645.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.74 | 10.63 | -27.9% |
| QLD1 | 12.77 | 9.40 | -26.4% |
| SA1 | 34.52 | 28.66 | -17.0% |
| TAS1 | 14.85 | 11.53 | -22.3% |
| VIC1 | 15.75 | 12.11 | -23.1% |
