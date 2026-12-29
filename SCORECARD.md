## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5633` (`v3`: 825 · `v4`: 1516 · `v5`: 3292)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,332,539.51` vs AEMO Baseline `A$1,918,949.67` (**+413,589.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,290,152.68` vs AEMO Baseline `A$1,879,218.85` (**+410,933.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,904.88` vs AEMO Baseline `A$63,849.36` (**-7,944.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,316,555.96` (`350.3 MWh`) vs AEMO Baseline `A$1,939,556.32` (`511.0 MWh`) (**+376,999.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.24 | 9.32 | -23.8% |
| QLD1 | 10.77 | 8.07 | -25.1% |
| SA1 | 27.71 | 22.37 | -19.3% |
| TAS1 | 19.64 | 13.60 | -30.7% |
| VIC1 | 24.23 | 17.40 | -28.2% |
