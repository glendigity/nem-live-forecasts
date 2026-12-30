## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6046` (`v3`: 825 · `v4`: 1516 · `v5`: 3705)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,400,529.96` vs AEMO Baseline `A$2,009,065.13` (**+391,464.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,355,500.67` vs AEMO Baseline `A$1,967,056.92` (**+388,443.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,945.94` vs AEMO Baseline `A$69,755.63` (**-8,809.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,425,702.95` (`427.8 MWh`) vs AEMO Baseline `A$2,029,055.14` (`142.4 MWh`) (**+396,647.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.23 | -23.2% |
| QLD1 | 10.94 | 8.12 | -25.7% |
| SA1 | 26.72 | 21.60 | -19.1% |
| TAS1 | 19.75 | 13.58 | -31.2% |
| VIC1 | 23.06 | 16.56 | -28.2% |
