## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5639` (`v3`: 825 · `v4`: 1516 · `v5`: 3298)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,332,194.40` vs AEMO Baseline `A$1,932,337.90` (**+399,856.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,289,699.23` vs AEMO Baseline `A$1,892,482.08` (**+397,217.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,932.95` vs AEMO Baseline `A$63,871.07` (**-7,938.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,328,335.64` (`366.6 MWh`) vs AEMO Baseline `A$1,946,070.05` (`408.8 MWh`) (**+382,265.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.24 | 9.32 | -23.9% |
| QLD1 | 10.80 | 8.10 | -25.0% |
| SA1 | 27.70 | 22.36 | -19.3% |
| TAS1 | 19.64 | 13.60 | -30.7% |
| VIC1 | 24.21 | 17.39 | -28.2% |
