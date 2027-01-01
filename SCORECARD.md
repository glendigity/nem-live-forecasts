## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6357` (`v3`: 825 · `v4`: 1516 · `v5`: 4016)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,537,013.48` vs AEMO Baseline `A$2,094,841.33` (**+442,172.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,489,529.22` vs AEMO Baseline `A$2,050,632.61` (**+438,896.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,343.79` vs AEMO Baseline `A$72,224.29` (**-8,880.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,552,873.01` (`631.4 MWh`) vs AEMO Baseline `A$2,122,856.89` (`587.6 MWh`) (**+430,016.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.77 | 9.11 | -22.6% |
| QLD1 | 10.78 | 8.02 | -25.6% |
| SA1 | 26.60 | 21.51 | -19.1% |
| TAS1 | 19.32 | 13.49 | -30.2% |
| VIC1 | 22.36 | 16.05 | -28.2% |
